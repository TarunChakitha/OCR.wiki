# OPTICAL CHARACTER RECOGNITION USING OPENCV AND TESSERACT -- IMAGE TO TEXT TO SPEECH
June 6, 2020
## ABSTRACT:
Optical Character Recognition, shortly abbreviated as OCR, is the process of extracting text from an image. This project is nothing but a direct application of OCR on an image to extract text from it. This work is distinguished by four parts. The first part is obtaining the image. The second is the processing of the image using OpenCV. The third is passing the image to tesseract and obtaining the text from it. The final part is to read the text using pyttsx3. The programming language used for this project is python.

***

## TABLE OF CONTENTS:
1. Introduction
2. System requirements
3. Literature survey
4. Code explanation
   * Importing necessary libraries
   * Reading the image
   * Removing shadows
   * Determining the skew
   * Correcting the skew
   * Binarizing the image
   * Image to text
   * Text to speech
5. Results 
6. Possible improvements and limitations
7. Conclusion

***
## Introduction
Optical Character Recognition, shortly abbreviated as OCR, is the process of extracting text from an image. Not only text from an image, but OCR is also a technology that enables you to convert different types of documents, such as scanned paper documents, PDF files, or images captured by a digital camera into editable and searchable data. However, there are several limitations of OCR that can result in an inaccurate or missing text which makes text-based classification difficult or impossible such as small font size of the text in documents, poor results with degraded documents, etc. so to increase the accuracy of OCR we use OpenCV to pre-process the images, or whatever they may be before performing OCR on them.

## SYSTEM REQUIREMENTS
### Smartware requirements:
1. Python3
2. Opencv 4.2.0
3. Numpy 1.18.1
4. Pytesseract 0.3.4
5. Pyttsx3 2.87
### Hardware requirements:
1. Mobilephone or a webcam with a resolution of at least 2MP or higher than that.

## LITERATURE SURVEY:
### What is Computer Vision?
Computer vision is a field of informatics, which teaches computers to see. It is a way the computer gathers and interprets visual information from the surrounding environment. Usually, the image is first processed on a lower level to enhance picture quality, for example removing noise and background (if necessary). Then the picture is processed on a higher level, for example detecting patterns and shapes, and thereby trying to determine, what is in the picture if the picture is being analyzed by machine learning. In our project, we do not have anything to do with computer vision except processing the image.

### What is OpenCV?
Open-source computer vision, shortly abbreviated as Opencv is a library of programming functions mainly aimed at real-time computer vision. It mainly focuses on image processing, video capture, and analysis including features like face detection and object detection. We can do pretty much anything we want using OpenCV to the images and videos. OpenCV-Python is a library of Python bindings designed to solve computer vision problems using the python programming language.

### What is Numpy?
NumPy, which stands for Numerical Python, is a library consisting of multidimensional array objects and a collection of functions for processing those arrays. Using NumPy, mathematical, and logical operations on arrays can be performed. As an image is digitally represented in the form of an n-dimensional array of pixel values, we need NumPy to process these arrays.

### What is OCR?
Widely used as a form of data entry from printed paper data records – whether passport documents, invoices, bank statements, computerized receipts, business cards, mail, printouts of static-data, or any suitable documentation – It is a common method of digitizing printed texts so that they can be electronically searched, stored more compactly, displayed on line, and used in machine processes such as machine translation, text to speech, etc.

### What is Tesseract?
Tesseract — is an optical character recognition engine with open-source code, this is the most popular and qualitative OCR-library. It was originally developed by Hewlett-Packard and is being developed by Google since 2005. Python-tesseract or pytesseract is an optical character recognition (OCR) tool for python.

## CODE EXPLANATION
### IMPORTING NECESSARY LIBRARIES
First, we import all the necessary libraries like OpenCV (cv2), NumPy, pytesseract, pyttsx3, and a few other libraries for computing.
### READING THE IMAGE
Now we read the image using OpenCV. By default, OpenCV reads images in BGR format.
* Input image:




















