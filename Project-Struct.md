# Project Struct

## setting

* rootRoute
```js
import './route';

//route is js file
rootRoute=route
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
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
route.methodMapper(route.GET, '/users/', getUsers, userMiddleWare);
```

* get
```js
import route;
import { getUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
route.get('/users/', getUsers, userMiddleWare);
```

* post
```js
import route;
import { addUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
route.post('/users/', addUsers, userMiddleWare);
```

* put
```js
import route;
import { updateUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
route.put('/users/', updateUsers, userMiddleWare);
```

* patch
```js
import route;
import { modifyUserPassword } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
route.patch('/users/', modifyUserPassword, userMiddleWare);
```

* delete
```js
import route;
import { deleteUser } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
route.patch('/users/', deleteUser, userMiddleWare);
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