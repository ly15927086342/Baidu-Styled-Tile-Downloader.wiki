![](https://raw.githubusercontent.com/ly15927086342/Baidu-Styled-Tile-Downloader/main/example/pic.png)

# Welcome to the Baidu-Styled-Tile-Downloader wiki!

This is a convenient tool for academic researchers to download Baidu Remote Sensing or personalized styled picture based on Chinese administrative subdivision. It is easy to install and operate.

# Usage

1. clone this package to local  
`git clone git@github.com:ly15927086342/Baidu-Styled-Tile-Downloader.git`

2. install independance as follows  
`pip install opencv-python==4.4.0`  
`pip install numpy==1.19.4+vanilla`  
`pip install Pillow==6.0.0`  
`pip install requests==2.20.0`  

3. edit the 'config.py'  
It's ok to use default style, just change the dir and file name. 

4. run the '__init__.py'  
`python __init__.py`

If success, you will see a dir including all tiles and a spliced result.jpg in your target dir. In future, any rectangle region will be supported to download all pictures.