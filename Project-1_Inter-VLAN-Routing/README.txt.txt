  
 Project: College Campus VLAN Network using Inter-VLAN Routing

       উদ্দেশ্য:

             এই প্রজেক্টের মূল উদ্দেশ্য হলো একটি College Campus এর জন্য আলাদা আলাদা Department অনুযায়ী  VLAN তৈরি করা এবং Inter-VLAN Routing ব্যবহার করে সব VLAN এর মধ্যে communication চালু করা।


      কিভাবে করেছি:

             প্রথমে একটি Switch এ VLAN 10, VLAN 20 এবং VLAN 30 তৈরি করেছি।

             প্রতিটি VLAN কে Department অনুযায়ী নাম দিয়েছি:

      VLAN 10 → Admin

      VLAN 20 → Teachers

      VLAN 30 → Students


   Switch এর Fa0/1-6 (FastEthernet port) গুলোকে আলাদা আলাদা VLAN এ assign করেছি।

   Switch এর Fa0/7 port কে Router এর সাথে Trunk mode এ যুক্ত করেছি।

   Router-এ Router-on-a-Stick(Subinterface) configuration করেছি।


   Router এর Gig0/0 physical interface এর উপর sub-interface তৈরি করেছি:

     Gig0/0.10 → VLAN 10

     Gig0/0.20 → VLAN 20

     Gig0/0.30 → VLAN 30

        প্রতিটি sub-interface এ আলাদা আলাদা IP address assign করেছি যা VLAN এর Default Gateway হিসেবে কাজ করে।

        সব PC-তে manually IP, Subnet Mask এবং Default Gateway সেট করেছি।


   IP Plan:

     VLAN 10 – Admin (192.168.10.0/24)
     VLAN 20 – Teachers (192.168.20.0/24)
     VLAN 30 – Students (192.168.30.0/24)


       ফলাফল:

     PC1 থেকে  PC6 = 192.168.30.11 = ping করা হয়েছে = Successful

     PC5 থেকে  PC3 = 192.168.20.10 = ping করা হয়েছে  = Successful

     PC4 থেকে  PC1 = 192.168.10.10  = ping করা হয়েছে  = Successful

   বি : দ্র - ping successful হতে কিছুটা  সময় লাগছে  ।