Welcome to the GliaRestAPI wiki!

Written with Django Rest Framework:  Django Rest Framework is is an ORM that wraps a sqlite database.

General overview of the API: 

The base API can be found here:
http://glia-env.y5rqrbpijs.us-west-2.elasticbeanstalk.com/Glia/

For the models themselves, please try some of the endpoints. Hopefully the API viewer is enjoyable enough to use :)

Endpoints: 

<code>/user/</code>

<h4>Returns a list of all the users available, as a list </h4>

<code>/user/<\<UUID4\>>/</code>

<h4> Returns the user object with the specified user UUID


<code>/conversation</code>

<h4> Returns a list of all the conversation objects available </h4>

<code>/conversation/Integer/</code>

<h4> Returns the conversation object with the specified Integer. (Since conversations are number from 1...N) </h4>

<code>/counselor/</code>

<h4>Returns a list of all the counselors available </h4>