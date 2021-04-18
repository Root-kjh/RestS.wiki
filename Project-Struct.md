# Project Struct

## setting

* rootRoute
```js
import './route';

rootRoute=route(route is js file)
```

* secret key
```js
secretKey = "jwtSignatureKey"
```

## route

* include
```js
import route;
import '../users/route.js' as userRoute;

route.include('/users/', userRoute);
```

* methodMapper
```js
import route;
import { getUsers } from '../users/views.js';

route.methodMapper(route.GET, '/users/', getUsers);
```

* get
```js
import route;
import { getUsers } from '../users/views.js';

route.get('/users/', getUsers);
```

* post
```js
import route;
import { addUsers } from '../users/views.js';

route.post('/users/', addUsers);
```

* put
```js
import route;
import { updateUsers } from '../users/views.js';

route.put('/users/', updateUsers);
```

* patch
```js
import route;
import { modifyUserPassword } from '../users/views.js';

route.patch('/users/', modifyUserPassword );
```

* delete
```js
import route;
import { deleteUser } from '../users/views.js';

route.patch('/users/', deleteUser);
```

## middleWare
```js
import middleWare from 'middleWare';

class customMiddleWare implements middleWare{
    function do(request){
        doSomething();
    };
}
```

## jwt

* createToken
```js
import jwt;

const username = "testUser";

token = jwt.createToken(username);
```

* getInfo
```js
import jwt;

username = jwt.getInfo(token);
```