# 7/17  
Installed anaconda and familiarized with Jupyter notebook  
followed few tutorials, found a good one. [link](https://www.topcoder.com/thrive/articles/python-for-character-recognition-tesseract)  
Got the very basic code for pytesseract:  


`import pytesseract`  
`from PIL import Image  `  
`img = Image.open("ocrtest.jpg")  `  
`resized_img = img.resize((600,400))  `  
`print(pytesseract.image_to_string(resized_img))  `  
`img.show()`


Ran into many errors:   
 - `FileNotFoundError`&`TesseractNotFoundError: tesseract is not installed or it's not in your PATH. See README file for more information.` could not find module pytesseract, so i had to include `pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'`  

Suddenly, I got the code to work once, it correctly read my jpg image with the text "It was the best of times, it was the worst of times...". Then, I tried a second time with same code, and i began to get errors. Then I found a stackoverflow question and it said to install Tesseract OCR from its official github page, not just pip install. Then I started getting this error after a while:  

 - `ImportError: cannot import name 'image_to_string' from partially initialized module 'pytesseract' (most likely due to a circular import)`  

I posted a question on stackoverflow, however none of the answers resolved the above error. I tried many solutions, like `pip uninstall pytesseract`, uninstalling and reinstalling the Tesseract OCR, renaming and deleting some files that the answer to my stackoverflow question said.
Spent many hours dealing with different errors, kept changing file names to avoid circular import. Could not solve.
# 7/18
Talked with Ajitha uncle in the morning,  
discussed to keep documenting my coding like a diary, and make a list of user specifications and requests. What my end goal will be, what problems I am solving, and what path I will take. Make a schedule for next 4 weeks of internship, change as needed.  
I also created this github account to keep track of all this in a wiki.
# 7/19
Errors were not stopping, so I finally uninstalled anaconda and everything it came with, including my jupyter notebook, and also uninstalled the Tesseract OCR. Then, I reinstalled everything, put in the correct basic code:  
`import pytesseract  `  
`from PIL import Image  `  
`pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'`  
`img = Image.open("ocrtest.jpg")  `  
`resized_img = img.resize((600,400))  `  
`print(pytesseract.image_to_string(resized_img))  `  
`img.show()`
And in the first try, it worked! And this time it kept working. It was able to correctly read the text on my image.  
I showed my parents and tried using different images with text, and I was really proud. I also added some code I found on Geeks for Geeks to make the program speak the words on the image, here is the code:  
`from gtts import gTTS `<--- for text to speech  
`import os`<--- for downloading and playing audio file  
`from PIL import Image`<--- to open the image for pytesseract   
`import pytesseract`<--- pytesseract  
`pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'`<--- specifying where my tesseract file is   
`im = Image.open("ocrtest.jpg")`<--- opening image for pytesseract  
`text = pytesseract.image_to_string(im, lang = 'eng')`<--- reading the image with pytesseract ocr  
`print(text)`<--- printing the text  
`language = 'en'`<--- specifying language for text to speech  
`speech = gTTS(text = text, lang = language, slow = False)`<--- specifying other details for TTS audio  
`speech.save("text.mp3")`<--- saving the audio file as text.mp3, whenever I run the program with new text, it replaces the text.mp3 file instead of making a new one  
`os.system("start text.mp3")`<--- opening and starting the audio  