<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> Хөөрхөн найз залуудаа зориуллаа 💕</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- floating hearts -->
    <div class="hearts">
        <span>❤️</span>
        <span>💖</span>
        <span>💕</span>
        <span>💗</span>
        <span>❤️</span>
    </div>

    <div class="card">
        <h1 class="fade-in">Хайр 💌</h1>

        <p class="fade-in delay">
            Чи миний инээмсэглэлийн  
            хамгийн сайхан шалтгаан юм шүү дээ. 

            Ойрын үед бидний харилцаа гунигт мөчүүдээр ч мөн будагдаж байгаа нь хэн
            хэнийг маань гуниглуулж байгаа нь их муухай байна.
            Хоёул өдөр ирэх тутам улам бүр л дотно болж, бие биесээ мэдэлцэж байгаа 
            тул ийм зүйлс болж байгаа байх. Хамтдаа энэ мөчүүдээ хүндээр хүлээн авалгүйгээр 
            бие биесийнхээ хэсэг бүрийг хүлээн зөвшөөрөхийг хичээж, нэг нэгнийхээ төлөө юмсыг
            нуулгүй ярилцахыг хичээе. 
            
            Хамгийн гол нь ямар ч маргалдааны дараа
            урьдынх шигээ бие биедээ хайр дүүрэн ханддаг хэвээрээ байна шүү.

            

        <button onclick="showLove()">Дар энийг ❤️</button>

        <p id="secret" class="secret">
            Миний нар, ХАЙРТАЙ ШДЭЭ 😘
        </p>
    </div>

    <script>
        function showLove() {
            document.getElementById("secret").classList.add("show");
        }
    </script>

</body>
</html>
