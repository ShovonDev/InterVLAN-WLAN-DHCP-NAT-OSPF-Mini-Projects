  
  Project: Small Office Wireless Network using Access Point

       উদ্দেশ্য:

             এই প্রজেক্টের উদ্দেশ্য হলো একটি ছোট অফিস নেটওয়ার্ক তৈরি করা যেখানে কিছু  ডিভাইস wired এবং কিছু devices (Laptop, Tablet, Phone, Printer) wireless Access Point এর মাধ্যমে সংযুক্ত হবে।

      কিভাবে করেছি:

             একটি Router 1941 ব্যবহার করেছি, Gig0/0 থেকে Switch-1-এ সংযুক্ত।

     Switch-1 থেকে  PC1 wired connection এ সংযুক্ত।

     Switch-1 এর Fa0/3 port এ Access Point সংযুক্ত করেছি।

    Access Point-এ Wireless SSID এবং security (WEP) configure করেছি:

     SSID: Khulna Office

     Authentication: WEP

     Key: 1234567890

   Wireless devices (PC2, Laptop, Tablet, Phone, Printer) Access Point এর সাথে wireless সংযুক্ত।

   Wireless devices-এ DHCP/static IP assign করা হয়েছে এবং  Router default gateway হিসেবে configure করা হয়েছে।

        সকল device-এ proper testing/ping করে connectivity verify করা হয়েছে।


   IP Plan:

             সহজ IP Plan (Small Office Wireless Network)

     Router → 192.168.10.1 (Default Gateway, সব devices এর জন্য)

     PC1 (wired) → 192.168.10.2

     PC2 (wireless) → 192.168.10.3

     Laptop → 192.168.10.4

     Tablet → 192.168.10.6

     Printer → 192.168.10.5

     Smartphone → 192.168.10.7

   Subnet Mask: সব devices এ 255.255.255.0
   Wireless SSID: Khulna Office
   Security: WEP
   Key: 1234567890


       ফলাফল:

     PC1 → ping (PC2, Laptop, Tablet, Phone, Printer) = Successful

     PC1 → ping 192.168.10.6 (Printer)
       Reply received, Printer reachable

     PC2 → ping 192.168.10.1 (Router)
      Reply received, Router reachable

     Laptop → ping PC1 / Printer
       All replies received, wireless & wired devices successfully communicate

   Wireless devices দিয়ে SSID Khulna Office ব্যবহার করে connect, WEP key 1234567890 validate করা হয়েছে।

     বি : দ্র - ping successful হতে কিছুটা  সময় লাগছে  ।


