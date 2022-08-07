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
# 7/21
I began thinking of ideas on how to find specific data in an image, like in the CIOMS form. I had an idea, instead of making pytesseract read the whole thing, make it read only a certain part of the image, where the data is located. I planned on doing this by giving the code certain coordinates to read within. Finally, I decided I would do this by cropping the image. I found code on Geeksforgeeks, that would open the image you provided, and you could click anywhere on the image and it would give you the coordinates of where you clicked. Here is the code:  
    # importing the module
    import cv2
      
    # function to display the coordinates of
    # of the points clicked on the image
    def click_event(event, x, y, flags, params):
     
        # checking for left mouse clicks
        if event == cv2.EVENT_LBUTTONDOWN:
     
            # displaying the coordinates
            # on the Shell
            print(x, ' ', y)
     
            # displaying the coordinates
            # on the image window
            font = cv2.FONT_HERSHEY_SIMPLEX
            cv2.putText(img, str(x) + ',' +
                        str(y), (x,y), font,
                        1, (255, 0, 0), 2)
            cv2.imshow('image', img)
 
        # checking for right mouse clicks    
        if event==cv2.EVENT_RBUTTONDOWN:
     
            # displaying the coordinates
            # on the Shell
            print(x, ' ', y)
 
            # displaying the coordinates
            # on the image window
            font = cv2.FONT_HERSHEY_SIMPLEX
            b = img[y, x, 0]
            g = img[y, x, 1]
            r = img[y, x, 2]
            cv2.putText(img, str(b) + ',' +
                        str(g) + ',' + str(r),
                        (x,y), font, 1,
                        (255, 255, 0), 2)
            cv2.imshow('image', img)
 
    # driver function
    if __name__=="__main__":
     
            # reading the image
        img = cv2.imread('ocrtest.jpg', 1)
 
        # displaying the image
        cv2.imshow('image', img)
     
        # setting mouse handler for the image
        # and calling the click_event() function
        cv2.setMouseCallback('image', click_event)
     
        # wait for a key to be pressed to exit
        cv2.waitKey(0)
     
        # close the window
        cv2.destroyAllWindows()  
If the code didn't formate correctly, here is where I got it from: https://www.geeksforgeeks.org/displaying-the-coordinates-of-the-points-clicked-on-the-image-using-python-opencv/  
Using this, I found the coordinates for each box of data, like patient initials, country, date, etc. Then, I had code that would crop the image to the coordinates I inputted and save it as a new one. Then, pytesseract would read that new cropped image. I did this for many boxes, up to box number 7. Link to the jupyter notebook with this program: http://localhost:8889/notebooks/OneDrive/Desktop/Scanning%20part%20of%20a%20page/scanning%20part%20of%20CIOMS%20form.ipynb  
However, this method is not efficient. Different companies might use different sizes of the form, meaning that the coordinates I used on my forms might not match the exact data on their forms. Also, the current code on the jupyter notebook link is showing an error, because I added code at the beginning that converted the cioms pdf to jpg, instead of using an external website. So now I am in the process of finding new coordinates, since the pdf-jpg converted code I used and the pdf-jpg converter website produce different sized images. However, I don't think I will continue finding all the new coordinates, because as I mentioned, this whole process is not efficient. However, I learned a lot and had fun doing this with the coordinate finder code.
# 7/24
Today, I spent a lot of time trying to learn more RegEx using this website, and it was pretty helpful: https://automatetheboringstuff.com/chapter7/  
I made some new patterns, like for finding an email:  
        emailRegex = re.compile(r'''(  
        [a-zA-Z0-9._%+-]+      # username  
        @                      # @ symbol  
        [a-zA-Z0-9.-]+         # domain name  
        (\.[a-zA-Z]{2,4})      # dot-something  
               )''', re.VERBOSE)  
 
and for finding a phone number:
`phoneNumRegex = re.compile(r'\d\d\d-\d\d\d-\d\d\d\d')`  
and for finding a name (first and last):
`nameRegex = re.compile(r'([A-Z][a-z]*)[\s-]([A-Z][a-z]*)')`  
and for finding a number heading ( like 1. or 13. ):
    `numberHeading = '([1-9]*)[\.]'`   
I put these new RegEx codes I made into the RegEx code I used on 7/19 ( scroll up), and it was able to find them on the fake invoice document.  

# 8/2  
I spend many days trying to figure out how to find data using Regular Expression (regex), but I could never get fully accurate data. I also don't know how to find data after a heading, for example "2. Country: USA", I can make it read the "2." but I don't know how make it read just past that and get the actual data,"Country: USA".  

I went back to my old idea of using coordinates. Previously, what I had done was use a program to give me the coordinates of where I clicked on an image, and then manually input that data into a separate program which would crop the image to the coordinates I fed it, and then it would perform the basic pytesseract code within that region. However, the process of manually inputting the coordinates from one program into another took too long, and the code would be unnecessarily lengthy, having to retype the ocr code for each data box.  
So what I did instead, was kind of put together both of the programs, where it would send the coordinates by itself to the ocr, which would then read it. Also, I made it so that it could store multiple coordinates, so all you had to do was just click the top left and bottom right corner of each data box you wanted to read. Those coordinates would be added to a list, then using a loop, the ocr would crop the image to the coordinates, and then print out all the data from each of the separate boxes. The code is found in "Getting data from CIOMS" folder, then "coordinates idea.ipynb".
