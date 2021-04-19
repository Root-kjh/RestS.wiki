# Project Struct

## runserver
```js
import runserver from 'core/runserver';
import './settings';

const server = runserver("0.0.0.0", 5000, settings);
```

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
import { include } from 'route';
import '../users/route.js' as userRoute;

include('/users/', userRoute);
```

* methodMapper
```js
import { methodMapper } from 'route';
import { getUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
methodMapper(route.GET, '/users/', getUsers, userMiddleWare);
```

* get
```js
import { get } from 'route';
import { getUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
get('/users/', getUsers, userMiddleWare);
```

* post
```js
import { post } from 'route';
import { addUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
post('/users/', addUsers, userMiddleWare);
```

* put
```js
import { put } from 'route';
import { updateUsers } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
put('/users/', updateUsers, userMiddleWare);
```

* patch
```js
import { patch } from 'route';
import { modifyUserPassword } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
patch('/users/', modifyUserPassword, userMiddleWare);
```

* delete
```js
import { delete } from 'route';
import { deleteUser } from '../users/views.js';
import { userMiddleWare } from '../middleWares/userMiddleWare';

//default middleware is none
delete('/users/', deleteUser, userMiddleWare);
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
import { createToken } from 'jwt';

const username = "testUser";

token = createToken(username);
```

* getInfo
```js
import { getInfo } from 'jwt';

username = getInfo(token);
```