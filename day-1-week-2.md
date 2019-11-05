Welcome to the lab-01 wiki!

How the internet works
Request something : Get (data)
Send something : Post (data)
REST; representational State Transfer:
Put request = updates
Delete request = delete something
When we make a request : 
1 method: get + something ($.get('path') path = url
2 Headers 
3 Body`-> (Exp: request.body.class )

after that the server respond with
Status
Headers
Body...
!!!!!!!!
to creat the app
touch server.js (if not we gonna have index.js)
npm init -y 
npm install --save express (intall and save the file express to node_modules)
npm i cors  (allows us to set up acces to our API )
npm i dotenv (environment variable)
delete node-module by rm-r
after that do npm i only to bring back node-modules

# in vscode:
'use srtict'

//npm packages -3rd party
require('dotenv').config();

const express - require('express'); first step for ever ;
const cors = require ('cors'); 
create .env and tape PORT = 3001
//application constant
const dotenv = require('dotenv');
const PORT = process.env.PORT || 3000;
//star now

app.get('/Cool', (request, response) =>{
response.send('Cool data from the /cool route')
});
app.listen(PORT, () => {
console.log(`listening( PORT ${PORT}`);
}
const app = express();
app.get('/location', (request, respponse) => {
//send the users current locations back to them
const geoData = require('./data/geo.json');
});
fuction Location(city, geoData){
this.search_query = cety;
this.formatted_query = geoData 

(response.status for send error) 
}
