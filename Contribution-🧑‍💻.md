pull request is welcome! 😄
## 🔧 Get Started
Here have some useful infomation to speed up your contribution
* 🏗 Structure of project - Get understand 
* 📝 Coding Style
* 🧰 Speed up coding with APIs

## Understanding MediaProcessor

What is the MediaProcessor? The Media Processor is a minimalist image Media editor.
![](https://user-images.githubusercontent.com/22980191/88569421-fdb89800-d06c-11ea-9c12-2cc048694304.png)
Any editing is based on "layers", the original file will not be destroyed before you change the photo. Just like talking on paper, you can try many different actions that will change to the essence of the file, such as flipping the picture, zooming the picture, etc.... These actions are all in the traditional drawing software, such as Photoshop, and the object of the picture will be changed.


Photoshop:
```
* Image
   ↓ (Change)
* Croped Image (You can't change this after action)
```
MediaProcessor:
```
1. 
* Image layer
* Filter-1 layer 
* Crop layer
* Filter-2 layer 
   ↓ (Change)
* Result image

2. Crop layer removed
* Image layer
* Filter-1 layer 
* Filter-2 layer 
   ↓ (Change)
* Result image
```

But if you use MediaProcessor to edit, the crop action is a layer, the layer accepts the resources above and then transfers the result from below. If the crop layer is removed, the result is that the picture is not cropped. With this operation, the user can edit the picture without affecting the overall project.

## 🌐 More Languages
* [🇹🇼 Taiwan Mandarin 台灣國語](https://github.com/ljcucc/MediaProcessor/wiki/TW-Contribution-%F0%9F%A7%91%E2%80%8D%F0%9F%92%BB---%E5%8D%94%E4%BD%9C)
* 🇭🇰 Simplified Chinese 簡體中文 (🚧 完成中…… 🚧)
## 🏗 Structure of project
（🚧 Working…… 🚧）