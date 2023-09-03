---
### Prerequesits
* romfs dump from MH4U. (Citra can dump it for you)
* A hex editor of your choice. I like HxD, 010 works great too. (Photos will be of HxD if you want to follow along easier.)
---
### Finding .arc Files
* Very first step is checking IDs. Go to [Kiranico](https://kiranico.com/en/mh4u) and find the weapons you want to transmog to and from.
* On the weapons pages, you want to inpsect element, and find the photo of the weapon. (Easiest way is to right click directly on the render of the weapon when you inspect.)
![image](https://github.com/Jemdot/mh-things/assets/122663239/3078d332-4dd6-417d-b0f1-cbefee80d5bf)
* So for CGore ls, our value is ken081 and saya081, or just 081. 
* Now you need to navigate to your dumped romfs, to the data folder. 
 ![image](https://github.com/Jemdot/mh-things/assets/122663239/9e1096cc-cde0-4ac7-ac12-0026c72b79b4)
* From here you want to search the ID of the weapon you want to use as the transmog. So in this case, swo081.