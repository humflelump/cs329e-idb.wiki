The **splash page** is what the user sees when the user first enters the website. It is very important as it sets the tone for the entire website.

# Image Carousel

The first thing the user will see is a large carousel which displays several music related images. It shows an image which is centered with the container. The carousel will flip through images automatically if the mouse isn't hovered over it. Otherwise, the user can flip through the images by clicking the arrows on the left and right of the screen or by clicking the circles at the bottom of the images. This carousel was implemented with bootstrap.

# Nav Bar

The next thing the user might notice is the navigation bar at the top of the page. It contains quick access to anywhere else on the site. By clicking on bands, labels, or genres, the user will see more options. This was also implemented with bootstrap. It will resize to fit the screen and even collapse into a button if the client is a mobile device or has a small screen.

# Band Content

The content below the carousel was implemented with bootstrap to keep the page responsive to different screen sizes. Each section is a contained in the row which is contained within a div with a class of "container". A hover property is set on the images which changes the cursor to 'pointer' and gives it a dashed outline and some padding. Additionally, all images are also links to their corresponding band's page. All images of band logos were found on Google Images.

# Editable Band Descriptions

Sometimes the band information may be inaccurate or incomplete. Too remedy this, the functionality to edit the text for the band descriptions was added to the website. Using Flask, the text for each band is stored in a python dictionary. There are three different versions of the index.html file the client can navigate too. The first one is the basic "/index" address. The "editable flag is set to False, so the user can't edit the descriptions, however an "Edit" button is shown to the user. Upon clicking the "Edit" button, a request to render the template with the "editable" flag set to True is sent to Flask. Thus, the user will see the same content, except all the text is now editable. Finally, the user can now click the "Save" button as which point the user will be routed to the "/textupdated" address. Back in the server, all the data sent from the form is stored back in the band description dictionary.