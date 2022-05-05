## Description:
### Results.java: 
In this class, the url and id of facebook images are fetched from the index.jsp page and then the images are sent to google cloud vision to get the labels if the image is not already present in Google Data Store. After the labels are fetched the label, id and url are added to Google Data Store and it page redirects to labels.jsp
### Search.java:
This class has a search label as input which is used to fetch images that have the same label. It fetches its url and then passes it on to output.jsp
