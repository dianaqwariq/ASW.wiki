 ### ## # we have 7 main features in our project : ** user API's** , **admin API's**, **projects functions** ,** chat API's**, **task API's** ,**feedback**, **pictures **, **tempreture ( as external API)**




**        ## We limited the access according to the role ( admin or user) : **
If the role is user then he is able to reach this premissions:   
/profile functions( /login and /register)
 and all the project functions: includes get all project and manage the feedback (display or add or delete or update),and search for projects by the skills or complexity ( group size) . 

Also he can take a look  on the picture and materials of the finished projects therefore, he will have enough details about  the project and give a rate to the projects.

In addition  the project owner can assigne tasks to his team or group, and only the user whom the task was assigned can update the task status from pending to in progress or denied or completed .
As well the users can connect with each others by sending  and receiving messages . 

if the admin logged in:
He can do all the features mentioned before  besides these features  (/adduser  /deleteusers and /updateuser ) 

**the temperature:**
 [the website we used for the external API](https://openweathermap.org/) , we enter the city name in vs code as an input  and we get the temperature on the postman as an output

**important note:** to have access to any of these features you have to sign in first the enter the authontication code .



how we handle if a non registed user is trying to access one of our functions:
`//auth.js in models`
`const jwt = require('jsonwebtoken');`
`require('dotenv').config();`

`const authenticateTokenHandler = (req, res, next) => {`
    `const authHeader = req.headers.authorization;`

    `if (authHeader) {`
        `const token = authHeader.split(' ')[1];`
        `jwt.verify(token, process.env.SECRET_KEY || 'fallbackSecret', (err, user) => {`
            `if (err) {`
                `console.error(err);`
                `return res.sendStatus(403);`
            `}`
            `req.user = user;`
            `next();`
        `});`
    `} else {`
        `res.sendStatus(401);`
    `}`
`};`

`const generateToken = (user) => {`
    `return jwt.sign(user, process.env.SECRET_KEY || 'fallbackSecret', { expiresIn: '24h' });`
`};` `};`
the provided code offers a secure, flexible, and maintainable approach to authentication within an application. By leveraging JWTs, middleware architecture, environment variables, token expiry, and error handling mechanisms, developers can implement robust authentication solutions that meet modern security standards and best practices.    
![image](https://github.com/dianaqwariq/ASW/assets/138616878/f1b81981-4509-481e-b5d5-442cdc544508)
 we used the auth Middleware so we can give premissions to 