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

##### Generating a signature in Node.js (outdated)

```js
var crypto = require('crypto');

var app_key = "9plmvlph";
var app_secret = "super_secret_key";
var user_id = "5432b03462ccc7ea7bcc2c41";
var expiration = Math.floor(Date.now() / 1000) + 180; // expires after 180 seconds

var str = app_key + app_secret + user_id + expiration;
var signature = crypto.createHash('md5').update(str).digest("hex");
```

##### Generating a signature in Coldfusion (outdated)

```js
app_key = "9plmvlph";
app_secret = "super_secret_key";
user_id = "5432b03462ccc7ea7bcc2c41";
timestamp = now().getTime() + 180; // expires after 180 seconds

str = app_key + app_secret + user_id + timestamp;
signature = LCase(Hash(str));
```

##### Generating a signature in Python (outdated)

```python
import md5
import time

app_key = "9plmvlph"
app_secret = "super_secret_key"
user_id = "5432b03462ccc7ea7bcc2c41"
timestamp = int(time.time() + 180) // expires after 180 seconds

str = app_key + app_secret + user_id + timestamp;

m = md5.new()
m.update(str)
signature = m.hexdigest()
```

##### Generating a signature in Ruby (outdated)

```ruby
require "digest"

app_key = "9plmvlph";
app_secret = "super_secret_key";
user_id = "5432b03462ccc7ea7bcc2c41";
timestamp = Time.now.to_i + 180; // expires after 180 seconds 

str = app_key + app_secret + user_id + timestamp;

signature = Digest::MD5.hexdigest(str);
```

##### Generating a signature in Go (outdated)

```go
package main

import (
    "strconv"
    "fmt"
    "time"
    "crypto/md5"
    "encoding/hex"
)

func main() {
   var app_key = "9plmvlph";
   var app_secret = "super_secret_key";
   var user_id = "5432b03462ccc7ea7bcc2c41";
   var timestamp = strconv.FormatInt(time.Now().Unix() + 180, 10); // expires after 180 seconds

   var str string = app_key + app_secret + user_id + timestamp;

   hasher := md5.New();
   hasher.Write([]byte(str));

   var signature = hex.EncodeToString(hasher.Sum(nil));

   fmt.Println(signature)
}
```