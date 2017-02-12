## What is Speaker Recognition API
 
  Basically this API's principle is similar to a using password.However this API has some different features and it is more appropriate for authenticity because a human has biometric characteristic such as voice,finger and face.Speaker Recognition was developed by using voice.Speaker Recognition has two phases verification and idetification.
In this link [https://www.youtube.com/watch?v=jarIq9s3w5c] ,you can see the identification of API and an example how it works.

## Verification

 Voice has unique characteristics that can be used to uniquely identify a person, just like a fingerprint. Using voice as a signal for access control and authentication scenarios has emerged as a new authentication experience for customers.
 In verification phase,system use a phrase for enrollment.While you are enrolling the your voice,data recognize the input and specific phrase.After that specific phrase and unigue voice are saved.Together, both extracted voice features and the chosen phrase form a unique voice signature.   
  
* The result of the verification is accept or reject.
* The confidence level of the verification is low,normal or high.

## Identification

    In verification phase,every voice which is a specific person to person is registered by data.I n verification phase a person don't have to read a simple phase.Enrollment for identification is provided during the reading any text.The voice is recorded for personel signature.After the enrollment ,the input voice is compared with all group members to determine whose voice it is.If input voice is matched with any voice of the list,the Speaker Identification API can automatically identify the person speaking in an audio file.

In this link,[https://www.microsoft.com/cognitive-services/en-us/speaker-recognition-api] you can make an example.
 