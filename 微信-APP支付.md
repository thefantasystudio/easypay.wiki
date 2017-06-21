### 发起请求
```php
use FantasyStudio\EasyPay\WeChat\App\App;

$app = new App();
$app->setMchId("123456");
$app->setAppId("123456");
$app->setApiKey("123456");
// 参数请参考 https://pay.weixin.qq.com/wiki/doc/api/app/app.php?chapter=9_1
$app->purchase([
    "out_trade_no" => "1239261721b16s61",
    "body" => "腾讯充值中心-QQ会员充值",
    "total_fee" => 1,
    "notify_url" => "http://xxx.com",
    "trade_type" => "APP",
    "product_id" => "12235413214070356458058"
]);

$result = $app->sendPaymentRequest();
var_dump($result->getRequestData()); //获取请求微信支付网关数据
var_dump($result->getResponseData()); //获取微信支付返回数据
var_dump($result->isSuccessful()); //获取请求状态
```