# Custom elements: building block of serious games

## Information presentation elements (level 0)

### Binary media files: media-uploader, media-content-viewer (images, video, sound)
Assuming conceptors already have digital content (i.e. an image illustrating a botanical property), they will likely want to import that content. The *media-uploader* is a generic component providing a file uploader compatible with the form based uploader defined in [RFC 1867](http://www.faqs.org/rfcs/rfc1867.html). 

Uploading events (onStart, onFinish, onProblem) are handled using callback functions. This allows media-uploader to trigger an update of the view when the upload is finished.

The *media-viewer* element is a generic renderer that renders a resource according to its [**content-type**](https://en.wikipedia.org/wiki/Media_type). The browser native renderer is used to render video/ and audio/ contents.
  
### Formatted text with media: static-content, static-content-viewer
The *static-content* element allows conceptor to create static web page. The advantage of having a dedicated component is to maintain consistency in the look and feel of the various information feedback from serious games. The *static-content-viewer* element renders dynamically the content of 

Through the use of predefined templates, differents kind of media content can be used (audio, video, image). The templating can also be used to help the user in understanding the application. **For instance one could imagine using different templates for botanical content and scenario or gaming content.**


The component is based on a [markdown editor](https://github.com/PolymerElements/marked-element), the *static-content-viewer* component renders dynamically the content being created. 

## Elements composed of static elements (level 1)


## Elements of level 2

## Elements of level 3