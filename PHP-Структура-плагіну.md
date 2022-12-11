Всі нижче наведені класи мають спільний namespace - *\Jet_FB_Custom_Gateway*

## Plugin
Це вхідна точка, через яку підключаються другорядні менеджери та контролери.

## GatewayManager
Клас, що відповідає за підключення контролеру шлюзу. Для цього ми маємо додати фільтр на хук `jet-form-builder/gateways/register`

```php
        public static function register() {
		add_action(
			'jet-form-builder/gateways/register',
			array( self::class, 'register_controller' )
		);
	}

	public static function register_controller( Gateway_Manager $manager ) {
		try {
			$manager->register_gateway( new GatewayController() );
		} catch ( Repository_Exception $exception ) {
			wp_die( $exception->getMessage() );
		}
	}
```
Або приклад за посиланням https://github.com/girafffee/jfb-custom-gateway/blob/dcf4c8171167fe2f138a50e168c2addbfedc0f77/includes/GatewayManager.php#L12-L25

## GatewayController
* extends `\Jet_Form_Builder\Gateways\Base_Scenario_Gateway`

Відповідає за визначення базових налаштувань платіжного шлюзу. Також для підтримки зворотної сумісності цей клас передає деяку локалізовану інформацію на сторону редактора форми.

### GatewayController::get_id `(string)`
Повертає унікальний *slug* платіжки. Наприклад платіжні системи PayPal та Stripe використовують `paypal` та `stripe` відповідно. Цей слаг використовується в межах роботи JetFormBuilder.

### GatewayController::get_name `(string)`
Повертає назву платіжки. Вона буде відображатись лише на сторінці редагування форми та на сторінці Single Payment у деталях платежу.

### GatewayController::options_list `(array)`
Один із методів що майже не впливає на роботу самого шлюзу. Тому його буде прибрано у версії 3.0 JetFormBuilder. Зараз ви можете повертати з нього пустий масив.

### GatewayController::get_scenario `(\Jet_Form_Builder\Gateways\Scenarios_Abstract\Scenario_Logic_Base)`
Фактично вам потрібно вписати наступну стрічку і нічого більше:
```php
return \Jet_FB_Custom_Gateway\ScenariosManager::instance()->get_logic( $this );
```
Цей метод виконується при сабміті форми. Плагін визначає який сценарій має бути задіяний покладаючись на налаштування форми.

### GatewayController::query_scenario `(\Jet_Form_Builder\Gateways\Scenarios_Abstract\Scenario_Logic_Base)`
Робить те саме, що і минулий метод `get_logic`. Але цей виконується на етапі після (не) проходження платіжного шлюзу. 

### GatewayController::additional_editor_data (`array`)
Цей метод використовується для передачі локалізованих даних на сторінку редагування форми. Вам не слід видаляти ті елементи масиву, що вже визначені
```php
return array_merge(
	array(
                
		'version'   => 1,
		'scenarios' => JFBTools::with_placeholder(
			ScenariosManager::instance()->view()->get_items_list(),
			__( 'Choose scenario...', 'jet-form-builder' )
		),
	),
	ScenariosManager::instance()->view()->get_editor_data()
);
```

## ScenariosManager
* extends `\Jet_Form_Builder\Gateways\Scenarios_Abstract\Scenarios_Manager_Abstract`
* use `\Jet_Form_Builder\Classes\Instance_Trait`

Це той самий менеджер, що має використовуватись у `GatewayController::get_scenario` та `GatewayController::query_scenario`

### ScenariosManager::__construct
У конструкторі ви маєте застосувати ```$this->set_logic_manager(...)``` та ```$this->set_view_manager(...)``` з репозиторіями, річ про які піде пізніше.
І після цього необхідно визвати батьківський конструктор.

## EditorManager
Клас, що відповідає за підключення скриптів (та стилів, якщо будуть) на сторінку редагування форми. Задля цього ми маємо додати екшен на хук `jet-form-builder/editor-assets/before`. Це може виглядати наступним чином:
```php
public static function register() {
	add_action(
		'jet-form-builder/editor-assets/before',
		array( self::class, 'register_assets' )
	);
}

public static function register_assets() {
	wp_enqueue_script(
		Plugin::instance()->slug,
		Plugin::instance()->plugin_url( 'assets/js/editor.js' ),
		array(),
		Plugin::instance()->get_version(),
		true
	);
}
```

---
## Connectors\PayNowConnector
Трейт, що налічує в собі лише один метод `::scenario_id` який повертає слаг одного зі сценаріїв. Залиште `PAY_NOW` тут для одноразових платежів і
`SUBSCRIBE_NOW` для регулярних платежів.

Використовується в класах:
- `Logic\PayNow`
- `View\PayNow`

---
## Logic\PayNow
* extends `\Jet_Form_Builder\Gateways\Scenarios_Abstract\Scenario_Logic_Base`
* use `Connectors\PayNowConnector`

### Logic\PayNow::$resource_id (int)
ID новоствореного запису у кастомній SQL-таблиці *_jet_fb_payments або *_jet_fb_subscriptions

### Logic\PayNow::after_actions (void)
Тут ви можете виконати такі дії:

1. Створіть екземпляр платежу за допомогою API запиту
2. Збережіть оплату в спеціальній таблиці. Приклад тут [\Jet_Form_Builder\Gateways\Paypal\Scenarios_Logic\Pay_Now::save_resource](https://github.com/Crocoblock/jetformbuilder/blob/main/includes/gateways/paypal/scenarios-logic/pay-now.php#L128)
3. Збережіть ідентифікатор щойно створеного запису Logic\PayNow::$resource_id
4. Необхідно зберегти адресу переадресації у полі response_data об'єкта `\Jet_Form_Builder\Actions\Action_Handler` під ключем `redirect`
`jet_fb_action_handler()->add_response( array( 'redirect' => $href ) );`

Також ви маєте бути впевненими що у формі є екшен Save Record, який зберігає всі значення полів. І до цього запису ви маєте "під'єднати" свій платіж або підписку за допомогою допоміжною таблиці. Ось приклад, як це можна зробити:
```php
/**
 * Runs after all actions are completed.
 */
public function after_actions() {
	// your logic

        // ID of the newly created record
        $this->resource_id = 123;

        // add hidden Save Form Record action to list with actions
	Save_Record::add_hidden();

        // we can't get the id of the saved record as it is created a bit later. 
        // That's why we add action to this hook.
	add_action(
		'jet-form-builder/form-handler/after-send',
		array( $this, 'attach_record_id' )
	);
}

/**
 * @throws Sql_Exception
 */
public function attach_record_id() {
	$record_id = jet_fb_action_handler()->get_context( Save_Record::ID, 'id' );

	if ( ! $record_id || ! $this->resource_id ) {
		return;
	}

	( new Payment_To_Record() )->insert(
		array(
			'record_id'  => $record_id,
			'payment_id' => $this->resource_id,
		)
	);
}
```

## Logic\Repository

---
## View\PayNow

## View\Repository

---
## RestApi\Controller

## RestApi\FetchPayNowEditor