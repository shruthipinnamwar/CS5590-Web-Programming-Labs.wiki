<h1>Lab Assignment-4</h1>

<h4>Team Details
Lab Id: 10</h4>
<blockquote>
 <p><strong>Name: </strong> Shruthi Pinnamwar</p>
 <p><strong>Email Id: </strong>spdb6@mail.umkc.edu</p>
<p><strong>Class Id: </strong>21</p>
 </blockquote>
<blockquote>
 <p><strong>Name: </strong>Anusha Muppalla </p>
 <p><strong>Email Id: </strong>amfb7@mail.umkc.edu</p>
 <p><strong>Class Id: </strong>17</p>
</blockquote>
<blockquote>
 <p><strong>Name: </strong>Vidyullatha Lakshmi Kaza </p>
 <p><strong>Email Id: </strong>vkrwc@mail.umkc.edu</p>
<p><strong>Class Id: </strong>11</p>
 </blockquote>

## Source Code : [Source Code](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/tree/master/Lab-4)

![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/1.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/2.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/3.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/4.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/5.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/6.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/7.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/8.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/9.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/10.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/11.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/12.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/13.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/14.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/15.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/16.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/17.png)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/18.jpg)
![](https://github.com/shruthipinnamwar/CS5590-Web-Programming-Labs/blob/master/Lab4/Documentation/19.png)



Lab-4
YouTube: https://youtu.be/3giLp0oIBRw
Main UI:
Task 1 - Storage: Used Firebase File Storage and Firebase Database.
Task 2 - Service: Used Camera & Media Feature.


 


Activity Transfer
 
We have 2 buttons in FIREBASE STORAGE Activity. Choose Button by clicking choose button we can select from gallery. Click Pic Button we can take a picture using camera. After taking a picture using camera we can upload this picture to firebase storage.
UI for Firebase Activity

 

•	Added JARS for Firebase.
 
 





•	When we Click CHOOSE, we will use Implicit Intent 'ACTION_GET_CONTENT'  
•	 
 










OnActivityResult:
 







•	We use “FilePath” Intent once the user clicks the UPLOAD button
 
•	For Clicked Picture, we will use bytedata  



UI Display
 

 

•	Once the Image upload is Successful, a TOAST will be displayed as an acknowledgment that the picture Upload is Successful.





Task 3 -  

•	UI
 


•	JAVA code for Instagram API Details.
 
It will check whether the input text is empty or not if it is empty a text error is displayed. If the person is an existing user follower count and the following count will be displayed. If the user doesn’t exist a Toast is displayed stating that use doesn’t exist.
 
 
Task 4 - For this Task, we used GridLayout 
 




•	UI for the Stored Images in GridLayout
 

•	Layout Code:
 
