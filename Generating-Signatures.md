Generating a signature
A validation key is generated used an sha1 hmac:

```
hash_hmac('sha1', sorted_values, secret)
```

##### Generating a signature in PHP

```php
$app_secret = 'password';
$request = array(
	'api_key'=>'12345abc', 
	'user_id' => '5432b03462ccc7ea7bcc2c41', 
	'first_name' => 'Joe', 
	'last_name'=>'Xample', 
	'email'=>'joex@domain.com', 
	'context_id'=>1,
	'context_name'=>'Group Name',
	'context_role'=>'presenter',
	'expiration'=>time() + 180; // expires after 180 seconds
);
ksort($request); // sort alphabetically by key
$request['hmac'] = hash_hmac('sha1', join('',array_values($request)), $app_secret);
```