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

I spent some time trying to add code that converted a pdf file to jpg, since my program could only read images. However, I wasn't able to get it.  
After making it speak the text that it detected, I found some code to take a picture with my laptop camera. My idea was to see if pytesseract ocr could detect text in a picture I took with my laptop camera. I added this taking a picture with camera code on top of the pytesseract basic code:  
#----------------------------------taking a picture vvvv------  
import cv2 as cv  

cam = cv.VideoCapture(0)     
s, img = cam.read()  
if s:  
    cv.namedWindow("cam-test")  #!!!!!--------tab this line and the next 4 lines -- I could not indent in github wiki text.
    cv.imshow("cam-test",img)  
    cv.waitKey(0)  
    #cv.destroyWindow("cam-test")  
    cv.imwrite("filename.jpg",img)  
#----------------------------------pytesseract ocr vvvv------  
from PIL import Image  
import pytesseract  
pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'  

im = Image.open("filename.jpg")  

text = pytesseract.image_to_string(im, lang = 'eng')  
print(text)  
#----------------------------------------------------------  

I was able to take a picture of anything with text, even handwriting, and the OCR was able to read it (about 80% of the time or if the picture was clear)!! I spent lot of time playing around with this and scanning different things around my house. This was my favorite part of this whole project so far. I am really excited about this. Then for fun I added the TTS code at the end of my Camera code above but it wasn't really useful since the OCR wasn't always accurate with camera photos.  

Later, following the basic tutorial mentioned on 7/17, I added code that highlighted individual characters in my code, and then later highlight words and data boxes.  
here is the result with individual characters:
<img width="523" alt="image" src="https://user-images.githubusercontent.com/109536245/180105228-53f6dd15-c812-4f23-9582-6f39f0ab54b3.png">  
and the code for individual characters: 
     
    import cv2  
    import pytesseract  
    pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'  
    img = cv2.imread('ocrtest.jpg')  
    
    h, w, c = img.shape  
    boxes = pytesseract.image_to_boxes(img)  
    for b in boxes.splitlines():  
        b = b.split(' ')  
        img = cv2.rectangle(img, (int(b[1]), h - int(b[2])), (int(b[3]), h - int(b[4])), (0, 255, 0), 2)  
    
    cv2.imshow('img', img)  
    cv2.waitKey(0)  
Here is the output for boxes of data - I used a fake invoice as my document:  
<img width="425" alt="image" src="https://user-images.githubusercontent.com/109536245/180106280-2951506d-c084-4cc2-8636-54219f42b701.png">  
Here is the code for the above output:  


    import cv2
    import pytesseract
    from pytesseract import Output
    pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'
    
    img = cv2.imread('invoice-sample.jpg')
    
    
    d = pytesseract.image_to_data(img, output_type=Output.DICT)
    print(d.keys())
    n_boxes = (len(d['text']))
    print(len(d['text']))
    for i in range(n_boxes):
        if int(float((d['conf'][i]))) > 60:
            (x, y, w, h) = (d['left'][i], d['top'][i], d['width'][i], d['height'][i])
            img = cv2.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 2)
    
    cv2.imshow('img', img)
    cv2.waitKey(0)  

Finally, I learned a little bit of ReGex and found specific info, such as dates, within the document using the ReGex `re.match()` function.  
Here is the output for finding the date within the fake invoice: 
<img width="483" alt="image" src="https://user-images.githubusercontent.com/109536245/180106666-90b2025f-7c7c-41be-9e01-1fdd682f2527.png">  
Here is the code for the above output:  

    import re
    import cv2
    import pytesseract
    from pytesseract import Output
    pytesseract.pytesseract.tesseract_cmd = r'C:\Users\shris\AppData\Local\Tesseract-OCR\tesseract.exe'
    
    
    img = cv2.imread('invoice-sample.jpg')
    '''
    #recizing image---optional if image size is too big -----------------------------------------------------------------------
    scale_percent = 50 # percent of original size
    width = int(img.shape[1] * scale_percent / 100)
    height = int(img.shape[0] * scale_percent / 100)
    dim = (width, height)
  
    # resize image
    img = cv2.resize(img, dim)#, interpolation = cv2.INTER_AREA)
    '''
    
    d = pytesseract.image_to_data(img, output_type=Output.DICT)
    keys = list(d.keys())

    date_pattern = '^(0[1-9]|[12][0-9]|3[01])/(0[1-9]|1[012])/(19|20)\d\d$' #this is the regex match code
    #name_pattern = '\d{1,5}(\s[-\w.,]*){1,6},\s[A-Z]{2}\s\d{5}\b' <-------------doesnt work...
    
    n_boxes = len(d['text'])
    for i in range(n_boxes):
        if int(float(d['conf'][i])) > 60:
    	    if re.match(date_pattern, d['text'][i]):
	            (x, y, w, h) = (d['left'][i], d['top'][i], d['width'][i], d['height'][i])
	            img = cv2.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 2)
    
    cv2.imshow('img', img)
    cv2.waitKey(0)

Today was a very long and good day and I made lot of progress.

# 7/20  
Dad gave 2 CIOMS forms and 2 MedWatch forms for me to test my data scanning code on. I had to use some resizing code since the images were too big. Here is the outcome for one page of a CIOMS file, it just highlighted all boxes of data:  
<img width="685" alt="image" src="https://user-images.githubusercontent.com/109536245/180107424-ee27caf4-46b0-4014-a3c3-0e9201baf2a3.png">  
