  
  Project: Multi-City Dynamic OSPF Routing
       

         উদ্দেশ্য:

             এই প্রজেক্টের মূল উদ্দেশ্য হলো তিনটি শহরের (Dhaka, Khulna, Rongpur) LAN এবং WAN নেটওয়ার্কের জন্য OSPF Routing সেটআপ করা।

      কিভাবে করেছি:

             তিনটি রাউটার ব্যবহার করেছি: R-DHAKA, R-KHULNA, R-RONGPUR

            প্রতিটি রাউটারের LAN জন্য  Fa0/0 ব্যবহার করা হয়েছে

            প্রতিটি রাউটারের WAN লিঙ্কের জন্য Serial0/0/0 এবং Serial0/0/1 ব্যবহার করা হয়েছে

            প্রতিটি রাউটারে OSPF 1 configure করা হয়েছে এবং সব নেটওয়ার্ক Area 0-এ add করা হয়েছে

            প্রতিটি PC তে IP, Subnet Mask, এবং Default Gateway সেট করা হয়েছে



   IP Plan:

      LAN Subnets

        Dhaka LAN → 192.168.10.0/24

        Khulna LAN → 192.168.20.0/24

        Rongpur LAN → 192.168.30.0/24

        WAN Subnets (Router-to-Router)

        Dhaka ↔ Khulna → 192.168.40.0/30

        Dhaka ↔ Rongpur → 192.168.50.0/30

        Khulna ↔ Rongpur → 192.168.60.0/30

        সবগুলো subnet একসাথে OSPF Area 0-এ অ্যাডভার্টাইজ করা হবে


        ফলাফল:
       Pc6 - Pc1= ping Successful

       PC-D1 → PC-R2 ping → Reply received

       PC-K1 → PC-D2 ping →  Reply received

       PC-R1 → PC-K2 ping →  Reply received

       ভেরিফিকেশন কমান্ড:

    ping <destination_IP>
    show ip route
    show ip ospf neighbor

           বি : দ্র - ping successful হতে কিছুটা  সময় লাগছে  ।