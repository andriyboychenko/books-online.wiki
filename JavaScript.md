### Create thumbnail image (Scale image)

This functionality is used to resize original image according to the thumbnail rules. It means that according to defined maximum width and height values, this function will scale the image

```js
/* Iterate through all images */
$(".image-centered").each(function() {
   var imageId = $( this ).attr("id");
   var imageToResize = document.getElementById($( this ).attr("id"));

   /* Max thumbnail width and height */
   var maxWidth = $("#image-max-width").val();
   var maxHeight = $("#image-max-height").val();
    
   /* Trick to obtain naturalWidth and naturalHeight*/       
   var newimage = new Image();
                
   $(newimage)
     .attr("src", imageToResize.src)
     .load(function() {
         var imgW = this.naturalWidth;
         var imgH = this.naturalHeight;
                        
         var resizingFactor = 1;
         if ( (maxWidth/imgW) < (maxHeight/imgH) ){
            resizingFactor = maxWidth/imgW;
         } else {
            resizingFactor = maxHeight/imgH;
         }
                        
         if (resizingFactor < 1) {
             var newImgW = Math.floor(imgW * resizingFactor);
             var newImgH = Math.floor(imgH * resizingFactor);
             $( imageToResize ).css("width",newImgW);
             $( imageToResize ).css("height",newImgH);  
                            
         }
    });
});
```
The following image is an example of how the function above works:
![](https://github.com/andriyboychenko/books-online/blob/master/catalogue/static/img/imagescale.png)