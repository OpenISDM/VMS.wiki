VMS is a web application which users access the **View** through browser. The browser renders the HTML and CSS for the client and sends a HTTP request to RESTful API endpoint on server. When receiving the HTTP request, the server processes it and sends an appropriate response to the client. 

![vms architecture](http://i.imgur.com/7iMdgrE.png)
_Architecture diagram_

### View
View provides navigation, rendering and submitting requests to the server.

* **Navigation**: It helps users to go to correct page by links or menu and ensures that users can navigate to views for which they are authorized.
* **Rendering**: It helps client render HTML. (eg. show messages for users)
* **Submitting requests**: 

### HTTP routing