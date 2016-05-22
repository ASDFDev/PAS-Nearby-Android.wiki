Welcome to the Nearby for ATS wiki. In this wiki you will find the necessary information about the Nearby for ATS project, as well as the underlying concepts behind it. 

# Summary

The Nearby for ATS project was created to add a pre-submission presence check for the SP ATS system. At the time of writing, the SP ATS has no system in place to verify the physical presence of students submitting their attendance code. As such, it is highly possible for students to mark their attendance despite not being in class. While there are rules in place to prevent such incidents from occurring, they are not strictly enforced most of the time. The system utilises Google's new [Nearby API](https://developers.google.com/nearby/) and its ultrasound feature. 

# Concepts

The Nearby for ATS project mainly uses the basic concept of sound to verify a student's presence. In this case, near-ultrasound is used, as it is inaudible to the human ear, and cannot be easily replicated. As a student has to be in the classroom to be considered 'present', this takes their own mobile device and turns it into a unique token that receives and/or broadcasts the near-ultrasound signals and turns them into readable values for the app to process. These values can either be the attendance code, authentication code, or two-factor authentication code. Due to the nature of classrooms, these near-ultrasound signals should not be able to be 'listened to' by a receiving device outside the classroom, making this a very effective method for verifying a student's presence. 

# Process

The Nearby for ATS project will use the [ATS Native UI](https://github.com/HexGate/ATS_NativeUI) project as a base. The student will be required to sign into their SPICE account, and go through both the [Nearby API](https://developers.google.com/nearby/) presence verification system and unique device ID checker on a proxy server to be able to submit the code received by the lecturer device. This is done so that:

- The student does not physically receives the code in readable form
- The student is physically present
- The student does not submit the code for multiple accounts

It is critical that any sent/received values are encrypted to prevent any possible sniffing by another device. 

As the range of a device's speakers are limited, student devices will also be able to broadcast the code received, immediately after successfully submitting it. However, they will not be able to submit another code within the 20 minute cool-down, determined and timed by a proxy server. 

![Annex A: ATS server checks](http://i.imgur.com/41gwmnO.png)