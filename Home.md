# Schema
Schema documentation for Wilmington University's SEO projects. The wiki contains examples and related schema's associated with wilmu.edu web content.

## Structured data that Google supports 
This is a partial list that contains only data that benefits Wilmington University.
- [Articles](https://developers.google.com/search/docs/appearance/structured-data/article)
- [Breadcrumbs](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb)
- [Carousel](https://developers.google.com/search/docs/appearance/structured-data/carousel)
Rich results that display in a sequential list or gallery from a single site. This feature must be combined with one of the following features: Course. (e.g., multiple courses)

- [Course](https://developers.google.com/search/docs/appearance/structured-data/course)
Educational courses that appear in a provider-specific list. Courses can include the course title, provider, and a short description.

- [Estimated Salary](https://developers.google.com/search/docs/appearance/structured-data/estimated-salary)
Salary estimate information, such as salary ranges and region-based salary averages for job types, displayed in the job search experience on Google.

- [Event](https://developers.google.com/search/docs/appearance/structured-data/event)
An interactive rich result that shows a list of organized events, such as concerts or art festivals, that people may attend at a particular time and place.

- [FAQ](https://developers.google.com/search/docs/appearance/structured-data/faqpage)
A Frequently Asked Question (FAQ) page contains a list of questions and answers pertaining to a particular topic.

- [How-To](https://developers.google.com/search/docs/appearance/structured-data/how-to)
A How-to walks users through a set of steps to successfully complete a task, featuring video, images, and text. (e.g., video tutorials, register, etc.)

- [Learning Video](https://developers.google.com/search/docs/appearance/structured-data/learning-video)
Help students and teachers discover and watch educational videos by adding Learning Video structured data to your educational videos.

- [Local Business](https://developers.google.com/search/docs/appearance/structured-data/local-business)
Business details displayed in the Google knowledge panel, including open hours, ratings, directions, and actions to book appointments or order items.

- [Logo](https://developers.google.com/search/docs/appearance/structured-data/logo)
Your organization's logo in search results and Google knowledge panel.

- [Product](https://developers.google.com/search/docs/appearance/structured-data/product)
(e.g., info, price, availability, ratings)

- [Q&A](https://developers.google.com/search/docs/appearance/structured-data/qapage)
Q&A Pages are web pages that contain data in a question and answer format, which is one question followed by its answers.

- [Sitelinks Search box](https://developers.google.com/search/docs/appearance/structured-data/sitelinks-searchbox)
A search box that is scoped to your website when it appears as a search result.

- [Speakable](https://developers.google.com/search/docs/appearance/structured-data/speakable)
TTS, read news stories??

- [Video](https://developers.google.com/search/docs/appearance/structured-data/video)
Video information in search results, with the option to play the video, specify video segments, and live-stream content.
## How to generate structured data


There are different ways to generate structured data with JavaScript, but the most common are:

- [Google Tag Manager](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript#use-google-tag-manager)
- [Custom JavaScript](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript#custom-javascript)
- [Merkle Schema Markup Generator](https://technicalseo.com/tools/schema-markup-generator/)
- [StackEdit](https://stackedit.io/app)
- [Dillinger](https://dillinger.io/)
	
## Use Google Tag Manager to generate JSON-LD dynamically

To generate structured data with Google Tag Manager, follow these steps:

1.  [Sign in to Google Tag Manager](https://tagmanager.google.com/)
2.  Add a new **Custom HTML** tag to the container.
3.  Paste the desired structured data block into the tag content.
4.  Install the container as shown in the **Install Google Tag Manager** section of your container's admin menu.
5.  To add the tag to your website, publish your container in the Google Tag Manager interface.
6.  [Test your implementation](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript#testing).

### Using variables in Google Tag Manager

Google Tag Manager (GTM) supports [variables](https://support.google.com/tagmanager/topic/7683268?ref_topic=3441647) to use information on the page as part of your structured data. 
Use variables to extract the structured data from the page instead of duplicating the information in GTM. 

| Built-in variables   |      User-defined variables      |
|---|---|
| For [web containers](https://support.google.com/tagmanager/answer/7182738?hl=en&ref_topic=7182737) |  For [web](https://support.google.com/tagmanager/answer/7683362?hl=en&ref_topic=9125128) |
| For [web containers](https://support.google.com/tagmanager/answer/7182738?hl=en&ref_topic=7182737) |    For [mobile](https://support.google.com/tagmanager/answer/7683157?hl=en&ref_topic=9125128)   |
| For [iOS containers](https://support.google.com/tagmanager/answer/7182836?hl=en&ref_topic=7182737) | [Format values in user-defined web variables](https://support.google.com/tagmanager/answer/9121006?hl=en&ref_topic=9125128) |
| For [Android containers](https://support.google.com/tagmanager/answer/7182414?hl=en&ref_topic=7182737) | |
#### Built-in variables
-  For [web containers](https://support.google.com/tagmanager/answer/7182738?hl=en&ref_topic=7182737).
- For [web containers](https://support.google.com/tagmanager/answer/7182738?hl=en&ref_topic=7182737).
- For [iOS containers](https://support.google.com/tagmanager/answer/7182836?hl=en&ref_topic=7182737).
- For [Android containers](https://support.google.com/tagmanager/answer/7182414?hl=en&ref_topic=7182737).

#### Create custom user-defined variables in Google Tag Manager
Create custom user-defined variables in Google Tag Manager to suit specific requirements that might not already be covered by [built-in variables](https://support.google.com/tagmanager/topic/7182737).
To create a new user-defined variable:
1.  In the left navigation, click **Variables**.
2.  In the User-Defined Variables section, click **New**.
3.  Click **Variable Configuration** and select the desired variable type. 
4.  Complete the options for the selected variable type.
5.  Name the variable. Use a naming scheme that is descriptive of the variable's function, e.g. "_Data Layer Variable - Product Name_."
6.  Click **Save**.

For example, you can dynamically create a [Recipe](https://developers.google.com/search/docs/appearance/structured-data/recipe) JSON-LD block that uses the page title as the recipe name by creating the following custom variable named `recipe_name`:

```javascript
function()  {  return document.title;  }
```

You can then use `{{recipe_name}}` in your custom tag HTML.

We recommend to create variables to collect all the necessary information from the page using variables.

Here is an example for the custom HTML tag content:
Assumes that you defined the variables recipe_name, recipe_image and recipe_author in GTM.
```json
<script type="application/ld+json">  
	{  
		"@context":  "https://schema.org/",  
		"@type":  "Recipe",  
		"name":  "{{recipe_name}}",  
		"image":  [ "{{recipe_image}}" ],  
		"author":  {  
		"@type":  "Person",  
		"name":  "{{recipe_author}}"  
	}  
}  
</script>```


# Dillinger
## _The Last Markdown Editor, Ever_

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

Dillinger is a cloud-enabled, mobile-ready, offline-storage compatible,
AngularJS-powered HTML5 Markdown editor.

- Type some Markdown on the left
- See HTML in the right
- ✨Magic ✨

## Features

- Import a HTML file and watch it magically convert to Markdown
- Drag and drop images (requires your Dropbox account be linked)
- Import and save files from GitHub, Dropbox, Google Drive and One Drive
- Drag and drop markdown and HTML files into Dillinger
- Export documents as Markdown, HTML and PDF

Markdown is a lightweight markup language based on the formatting conventions
that people naturally use in email.
As [John Gruber] writes on the [Markdown site][df1]

> The overriding design goal for Markdown's
> formatting syntax is to make it as readable
> as possible. The idea is that a
> Markdown-formatted document should be
> publishable as-is, as plain text, without
> looking like it's been marked up with tags
> or formatting instructions.

This text you see here is *actually- written in Markdown! To get a feel
for Markdown's syntax, type some text into the left window and
watch the results in the right.

## Tech

Dillinger uses a number of open source projects to work properly:

- [AngularJS] - HTML enhanced for web apps!
- [Ace Editor] - awesome web-based text editor
- [markdown-it] - Markdown parser done right. Fast and easy to extend.
- [Twitter Bootstrap] - great UI boilerplate for modern web apps
- [node.js] - evented I/O for the backend
- [Express] - fast node.js network app framework [@tjholowaychuk]
- [Gulp] - the streaming build system
- [Breakdance](https://breakdance.github.io/breakdance/) - HTML
to Markdown converter
- [jQuery] - duh

And of course Dillinger itself is open source with a [public repository][dill]
 on GitHub.

## Installation

Dillinger requires [Node.js](https://nodejs.org/) v10+ to run.

Install the dependencies and devDependencies and start the server.

```sh
cd dillinger
npm i
node app
```

For production environments...

```sh
npm install --production
NODE_ENV=production node app
```

## Plugins

Dillinger is currently extended with the following plugins.
Instructions on how to use them in your own application are linked below.

| Plugin | README |
| ------ | ------ |
| Dropbox | [plugins/dropbox/README.md][PlDb] |
| GitHub | [plugins/github/README.md][PlGh] |
| Google Drive | [plugins/googledrive/README.md][PlGd] |
| OneDrive | [plugins/onedrive/README.md][PlOd] |
| Medium | [plugins/medium/README.md][PlMe] |
| Google Analytics | [plugins/googleanalytics/README.md][PlGa] |

## Development

Want to contribute? Great!

Dillinger uses Gulp + Webpack for fast developing.
Make a change in your file and instantaneously see your updates!

Open your favorite Terminal and run these commands.

First Tab:

```sh
node app
```

Second Tab:

```sh
gulp watch
```

(optional) Third:

```sh
karma test
```

#### Building for source

For production release:

```sh
gulp build --prod
```

Generating pre-built zip archives for distribution:

```sh
gulp build dist --prod
```

## Docker

Dillinger is very easy to install and deploy in a Docker container.

By default, the Docker will expose port 8080, so change this within the
Dockerfile if necessary. When ready, simply use the Dockerfile to
build the image.

```sh
cd dillinger
docker build -t <youruser>/dillinger:${package.json.version} .
```

This will create the dillinger image and pull in the necessary dependencies.
Be sure to swap out `${package.json.version}` with the actual
version of Dillinger.

Once done, run the Docker image and map the port to whatever you wish on
your host. In this example, we simply map port 8000 of the host to
port 8080 of the Docker (or whatever port was exposed in the Dockerfile):

```sh
docker run -d -p 8000:8080 --restart=always --cap-add=SYS_ADMIN --name=dillinger <youruser>/dillinger:${package.json.version}
```

> Note: `--capt-add=SYS-ADMIN` is required for PDF rendering.

Verify the deployment by navigating to your server address in
your preferred browser.

```sh
127.0.0.1:8000
```

## License

MIT

**Free Software, Hell Yeah!**

[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job. There is no need to format nicely because it shouldn't be seen. Thanks SO - http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)

   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>

