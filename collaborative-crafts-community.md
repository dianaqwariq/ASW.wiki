 ### ## # we have 7 main features in our project : ** user API's** , **admin API's**, **projects functions** ,** chat API's**, **task API's** ,**feedback**, **pictures **, **tempreture ( as external API)**




**        ## We limited the access according to the role ( admin or user) : **
If the role is user then he is able to reach these CURD operations:   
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


``//auth.js in models``

``const jwt = require('jsonwebtoken');``
``require('dotenv').config();``

``const authenticateTokenHandler = (req, res, next) => {``
    ``const authHeader = req.headers.authorization;``

    ``if (authHeader) {``
        ``const token = authHeader.split(' ')[1];``
        ``jwt.verify(token, process.env.SECRET_KEY || 'fallbackSecret', (err, user) => {``
            ``if (err) {``
                ``console.error(err);``
                ``return res.sendStatus(403);``
            ``}``
            ``req.user = user;``
            ``next();``
        ``});``
    ``} else {``
        ``res.sendStatus(401);``
    ``}``
``};``

``const generateToken = (user) => {``
``return jwt.sign(user, process.env.SECRET_KEY || 'fallbackSecret', { expiresIn: '24h' });``
``};` `};``



the provided code offers a secure, flexible, and maintainable approach to authentication within an application. By leveraging JWTs, middleware architecture, environment variables, token expiry, and error handling mechanisms, developers can implement robust authentication solutions that meet modern security standards and best practices.     

**we used the roles . just the admin can delete or update the user . **
static async updateuser(req, res) {
        const { id } = req.params;
        const { name, email, password, city, location, phone, gender } = req.body;
        const user = req.user; 
    
        if (!user || (user.role !== 'admin' && user.id !== id)) {
            return res.status(403).send("You do not have permission to update this user.");
        }
    
        try {
            if (user.role === 'admin' || user.id === id) {
                const result = await userModel.updateUserById(id, name, email, password, city, location, phone, gender);
                if (result) {
                    return res.send("User updated successfully");
                } else {
                    return res.status(404).send("User not found or failed to update user");
                }
            } else {
                return res.status(403).send("You do not have permission to update this user.");
            }
        } catch (error) {
            console.error("Error updating user:", error);
            return res.status(500).send("Internal server error");
        }
    }


 and we did add this code to make sure that the specified user is the only one how can shange the task status ( we used something similar in the send message method , so we can sure the the email was entered in the body is the same email exist on the token ) : 

`const updateTaskStatus = (req, res) => {`
    `const { taskId, newStatus } = req.body;`
    `const userEmail = req.user.email; // Get the email from the decoded token`
    `console.log('User Email:', userEmail); // Debugging log`

    `const updateQuery = 'UPDATE tasks SET status = ? WHERE task_id = ? AND assigned_to = (SELECT id FROM users WHERE email = ?)';`
    `db.query(updateQuery, [newStatus, taskId, userEmail], (err, result) => {`
        `if (err) {`
            `console.error('Error updating task status:', err);`
            `res.status(500).json({ error: 'Failed to update task status' });`
            `return;`
        `}`
        `if (result.affectedRows === 0) {`
            `console.log('No rows affected. Task not updated.');`
            `res.status(404).json({ error: 'Task not found or you are not authorized to update this task' });`
            `return;`
        `}`
        `res.json({ message: 'Task status updated successfully' });`
    `});`
`};`


and we been carefull to seperate the application code into multi folders according to the characteristics  ao it will be easier to maintain and more flixable  .









![image](https://github.com/dianaqwariq/ASW/assets/138616878/5b347956-5822-4b43-a263-922fecc17ae0)










**we used layerd and restful API**




Dependents used in this project

"axios": [Axios](https://www.npmjs.com/package/axios)

"bcrypt": [Bcrypt](https://www.npmjs.com/package/bcrypt)

"dotenv": [Dotenv](https://www.npmjs.com/package/dotenv)

"express": [Express](https://www.npmjs.com/package/express)

"jsonwebtoken": [JSON Web Token](https://www.npmjs.com/package/jsonwebtoken)

"mysql": [MySQL](https://www.npmjs.com/package/mysql)

"nodemon": [Nodemon](https://www.npmjs.com/package/nodemon)

"npx": [NPM Exec](https://www.npmjs.com/package/npx)

"path": [Path](https://www.npmjs.com/package/path)

"multer":[multer](https://www.npmjs.com/package/multer)

"promise-mysql": [Promise MySQL](https://www.npmjs.com/package/promise-mysql)