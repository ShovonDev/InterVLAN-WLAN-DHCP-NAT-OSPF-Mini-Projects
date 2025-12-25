  
  Project: Dynamic NAT Office Network using NAT Router & ISP Router
       

          উদ্দেশ্য:

               এই প্রজেক্টের উদ্দেশ্য হলো একটি Private Office LAN থেকে Public Server এ access নিশ্চিত করা NAT (Network Address Translation) ব্যবহার করে।


         কিভাবে করেছি:

          Office LAN তৈরি করেছি 4 PCs এবং একটি Switch দিয়ে।

           Router-1 ব্যবহার করেছি NAT-enabled router হিসেবে:

              G0/0 → Inside network (Private LAN)

              G0/1 → Outside network (Public / ISP side)

         ISP Router ব্যবহার করেছি Public server connect করার জন্য।

           NAT configuration setup করেছি:

           Access-list 1 দিয়ে private network define করেছি

           Public IP pool তৈরি করেছি (203.0.113.10 – 203.0.113.12)

         Dynamic NAT apply করেছি router-1 এ

           Static routing configure করেছি যাতে return path ঠিক থাকে।

                             সব device এ IP assign করে ping ও connectivity test করেছি।



   IP Plan:

                আপনার Dynamic NAT Project অনুযায়ী subnet সংখ্যা সহজভাবে বলা যায়:

      Private LAN (Office Network) → 192.168.10.0/24

                এটা 1টা subnet।

                যেটাতে PC1–PC4 এবং Router-1 G0/0 আছে।

      Public / NAT Network → 203.0.113.0/30 (Router ↔ ISP)

                এটা 1টা subnet।
 
            Router G0/1 এবং ISP G0/0 এর মধ্যে।

            Public Server Network → 198.51.100.0/24

                               এটা 1টা subnet।

        ISP G0/1 এবং Server আছে।


      মোট subnet = 3টি subnet

        Private LAN = 1

        NAT/Public link = 1

        Server/Public network = 1


       ফলাফল:

     PC1 → ping 198.51.100.10 (Server)
   Reply received, NAT successful

     PC2 → ping Server
   Reply received, all private PCs can reach public server

     Router-1 → show ip nat translations
   NAT table shows private-to-public translation

     Router-1 → show ip nat statistics
   Counters increment on successful translation

     Routing verified with show running-config and ping tests

          বি : দ্র - ping successful হতে কিছুটা  সময় লাগছে  ।