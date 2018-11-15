### 生成支付宝客户端请求参数
```php
use FantasyStudio\EasyPay\AliPay\App\App;

$app = new App();
$app->setSignType("RSA2");
$app->setPrivateKey("你的私钥内容");
$app->setAppId("123456");
$app->setNotifyUrl("http://xxx.com");
$app->setPublicKey("支付宝公钥内容");
//请求参数请参考 https://docs.open.alipay.com/api_1/alipay.trade.precreate
$qr->purchase([
    "out_trade_no" => "商户内部订单号",
    "total_amount" => "0.01",
    "subject" => "test",
    "product_code" => "QUICK_MSECURITY_PAY",
]);

$result = $app->sendPaymentRequest();
// $result 即是客户端发起支付使用的字符串参数。
```

