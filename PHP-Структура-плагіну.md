* `\Jet_FB_Custom_Gateway\Plugin`
* `\Jet_FB_Custom_Gateway\GatewayManager`
* `\Jet_FB_Custom_Gateway\GatewayController`
* `\Jet_FB_Custom_Gateway\ScenariosManager`
* `\Jet_FB_Custom_Gateway\Tools`
* `\Jet_FB_Custom_Gateway\EditorManager`
* `\Jet_FB_Custom_Gateway\Connectors` (namespace)
  * `\Jet_FB_Custom_Gateway\Connectors\PayNowConnector`
* `\Jet_FB_Custom_Gateway\Logic` (namespace)
  * `\Jet_FB_Custom_Gateway\Logic\PayNow`
  * `\Jet_FB_Custom_Gateway\Logic\Repository`
* `\Jet_FB_Custom_Gateway\RestApi` (namespace)
  * `\Jet_FB_Custom_Gateway\RestApi\Controller`
  * `\Jet_FB_Custom_Gateway\RestApi\FetchPayNowEditor`
* `\Jet_FB_Custom_Gateway\View` (namespace)
  * `\Jet_FB_Custom_Gateway\View\PayNow`
  * `\Jet_FB_Custom_Gateway\View\Repository`


## \Jet_FB_Custom_Gateway\Plugin
Це вхідна точка, через яку підключаються другорядні менеджери та контролери.

## \Jet_FB_Custom_Gateway\GatewayManager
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

## \Jet_FB_Custom_Gateway\GatewayController