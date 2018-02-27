A number of things need to happen before an image is available to be served on the main site.
### upload the image to s3

currently, the [vogel image server](https://github.com/watzek/vogel.git) looks for images in the root of the `vogel-iiif` s3 bucket - in the future, it should be able to handle images in folders as well.

you can upload the original quality image in any format (.tif is good for maximum quality) to this bucket using the s3 console. the image doesn't need any special permissions and won't be accessible from the web, but vogel can read from it using a special set of AWS credentials that is already set up.

### create and upload an image manifest

image manifests are json files that describe the image, including a link to a location where it is served via iiif (from vogel) as well as some metadata about the image. you can create an image manifest by hand, or use tools like the [online manifest editor](http://iiif.bodleian.ox.ac.uk/manifest-editor/#/?_k=jspvnu) to work with a gui.

you can read more about the structure of a manifest file on the [iiif presentation api webpage](http://iiif.io/api/presentation/2.1/).

when the manifest is complete, it needs to be served from the `manifests.brainbow.watzek.cloud` container so that it can be accessed from `brainbow.watzek.cloud`. to do this, you can add the json file to the docker nfs volume for the manifests. the manifests container is a simple apache docker image; all of its `/usr/local/apache2` directory is mounted on the watzek.cloud hosts at `~/nfs/brainbow-manifests`. the web root for the server is the `htdocs` folder. you can `scp` a manifest file to `~/nfs/brainbow-manifests/htdocs`, or use an ftp client, and the file will be served at `manifest.brainbow.watzek.cloud/filename.json`.

### create a new page with an embedded viewer for the image

the `functions.php` file includes a shortcode to create and embed the [universal viewer](https://github.com/UniversalViewer/universalviewer), an iiif image viewer, into the page. the universal viewer consumes manifest json files and generates a UI based on them. 

to embed a manifest file called example.json which we had already uploaded to the manifests container, we would write the following in a new page in wordpress:
```
[viewer uri="http://manifests.brainbow.watzek.cloud/example.json" style="height:700px;"]
```
the above properties are required for the viewer to render correctly (width can be set automatically). in general, you can pass options to the shortcode and it will append `data-` and render them as attributes (e.g. `rotation="0"` would render the html `data-rotation=0`). you can find more information about embed options for the viewer [here](https://github.com/UniversalViewer/universalviewer/wiki/Embedding).
