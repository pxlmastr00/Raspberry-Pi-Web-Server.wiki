# How to make sites look normal instead of having .html at the end

> Goal: To make a subsite like /hello instead of the normal /hello.html

## Setup

If you haven't already, **install the program.**

## Making the site

1. Navigate to your site's folder
```
cd /home/pi/server/html
```
2. Edit the folders.
  
First, we will create a new folder.
```
mkdir othersite
```
This will make your subsite /othersite. Change it at will.

3. Make the site's index by creating an index.html file.

4. Link to the new site

Make a link in your webpage pointing to /othersite or what you want the other site to be. Here's an example:
```
<a href="/othersite">OtherSite</a>
```
