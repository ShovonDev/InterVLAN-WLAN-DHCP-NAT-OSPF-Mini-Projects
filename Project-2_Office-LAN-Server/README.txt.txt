  
  Project: Office LAN and Server LAN with Inter-Subnet Routing


       উদ্দেশ্য:

            এই প্রজেক্টের উদ্দেশ্য হলো একটি Office Network এবং একটি Server Network আলাদা Subnet-এ তৈরি করা এবং Router ব্যবহার করে দুইটি Subnet-এর মধ্যে communication চালু করা।

      কিভাবে করেছি:

            একটি Router ব্যবহার করে দুইটি আলাদা Subnet তৈরি করেছি:

       Office LAN → 192.168.10.0/24

       Server LAN → 192.168.11.0/24

    Router এর দুইটি interface (G0/0 ও G0/1) তে আলাদা IP assign করেছি।

    Switch-1 কে Office LAN এর জন্য এবং Switch-2 কে Server LAN এর জন্য ব্যবহার করেছি।

    Router G0/0 interface এ ip helper-address ব্যবহার করেছি যেন Office LAN এর DHCP   request গুলো Server LAN এর DHCP Server এ forward হয়।

    Server LAN এ DHCP, DNS এবং Web Server configure করেছি।

    Office LAN এর সব PC কে DHCP mode এ রেখেছি যাতে তারা automatic IP পায়।

          সব device এর Default Gateway হিসেবে Router interface IP ব্যবহার করেছি।


   IP Plan:

     Router G0/0 → 192.168.10.1 /24 (Office LAN Gateway)
     Router G0/1 → 192.168.11.1 /24 (Server LAN Gateway)

   Office LAN (DHCP Clients)
     PC1 – PC5 → 192.168.10.100 – 192.168.10.110
     Subnet Mask → 255.255.255.0
     Default Gateway → 192.168.10.1
     DNS Server → 192.168.11.11

   Server LAN (Static IP)
     DHCP Server → 192.168.11.10 /24
     DNS Server → 192.168.11.11 /24
     Web Server → 192.168.11.30 /24
     Default Gateway → 192.168.11.1


       ফলাফল:

     PC1 → ping 192.168.10.1
   Reply received (Office Gateway reachable)

     PC1 → ping 192.168.11.1
   Reply received (Server LAN Gateway reachable)

     PC1 → ping 192.168.11.30
   Reply received (Web Server reachable)

     PC1 → Web Browser → http://192.168.11.30
   Web page successfully loaded from Web Server

     PC5 → Web Browser → http://www.prothomalo.com
   Web page successfully loaded from Web Server



    সব ping এবং web test সফল হওয়ায় প্রমাণিত হয় যে Inter-Subnet Routing, DHCP, DNS এবং Web services সঠিকভাবে কাজ করছে।

    বি : দ্র - ping successful হতে কিছুটা  সময় লাগছে  ।

