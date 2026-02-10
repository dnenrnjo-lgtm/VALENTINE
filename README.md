# VALENTINE
BABY

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>My baby 💚 </title>

<style>
    body {
        margin: 0;
        min-height: 100vh;
        background: linear-gradient(135deg, #e9fdf0, #c9f3da);
        font-family: 'Georgia', serif;
        display: flex;
        justify-content: center;
        align-items: center;
        padding: 40px 0;
    }

    .container {
        position: relative;
        width: 85%;
        max-width: 950px;
        background: rgba(255, 255, 255, 0.9);
        padding: 50px;
        border-radius: 25px;
        box-shadow: 0 0 40px rgba(46, 139, 87, 0.35);
        border: 2px solid #a6e6c1;
    }

    /* Title area with pictures */
    .title-area {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 25px;
    }

    .title-area img {
        width: 90px;
        height: 90px;
        object-fit: cover;
        border-radius: 15px;
        box-shadow: 0 0 15px rgba(46, 139, 87, 0.4);
    }

    h1 {
        text-align: center;
        color: #2f7f5f;
        font-size: 40px;
        margin: 0 20px;
        flex: 1;
    }

    .subtitle {
        text-align: center;
        font-style: italic;
        color: #4d9a7b;
        margin-bottom: 35px;
        font-size: 18px;
    }

    .letter-space {
        background-color: #f6fff9;
        border: 2px dashed #7fcfa1;
        border-radius: 18px;
        padding: 40px;
        font-size: 18px;
        line-height: 2;
        color: #2f7f5f;
        min-height: 450px;
        white-space: pre-wrap;
    }

    .choices {
        margin-top: 30px;
        display: flex;
        justify-content: center;
        gap: 50px;
        font-size: 18px;
        color: #2f7f5f;
    }

    .choices label {
        cursor: pointer;
    }

    .footer {
        text-align: center;
        margin-top: 35px;
        font-style: italic;
        color: #3b8f6c;
        font-size: 16px;
    }

    /* Butterflies */
    .butterfly {
        position: absolute;
        font-size: 42px;
        animation: float 6s ease-in-out infinite;
        opacity: 0.85;
    }

    .left1 { left: -30px; top: 150px; }
    .left2 { left: -40px; top: 380px; animation-delay: 2s; }
    .right1 { right: -30px; top: 200px; }
    .right2 { right: -40px; top: 450px; animation-delay: 3s; }

    @keyframes float {
        0% { transform: translateY(0); }
        50% { transform: translateY(-20px); }
        100% { transform: translateY(0); }
    }
</style>
</head>
 

<div class="container">

    <!-- Butterflies -->
    <div class="butterfly left1">🦋</div>
    <div class="butterfly left2">🦋</div>
    <div class="butterfly right1">🦋</div>
    <div class="butterfly right2">🦋</div>

    <!-- Title with images -->
    <div class="title-area">
        <img src="1.jpg" alt="Left Picture">
        <h1>My baby 💚</h1>
        <img src="2.jpg" alt="Right Picture">
    </div>

    <div class="subtitle">
        A magical place where my heart speaks only for you
    </div>

    <!-- LONG MESSAGE SPACE -->
    <div class="letter-space">
Hiii babyyy ko, it is my first time to use your laptop po, so I plan or mag make ug letters for you, babyy. So I decided to use this coding apps for as much as I can, so nag make nalang kog letters using aning pag code-code sa imong laptop, baby ko. Then I hope ma-appreciate gihapon nimo akong efforts para ani nga butang, baby ko, kay you know man jud personally nga wala na jud tay ka kwarta-kwarta, wala koy ma-afford para saimo. Then mao nalang ni akong gibuhat para saimo, baby ko.

Babyy, I'm so sorry kaayo, babyy, sa akong mga sala nga mga nabuhat, palanga ko. I know man po, baby, nga gikapoy naka po, babyy ko, pero I hope nga kana imong kakapoy po, baby, is mawala ra na puhon, baby ko, sa mga buhaton nako nga things para saimo nga ikaayo sa ato, babyy.

And babyy, mao diay ni akong gi-say saimo nga gi-effort nako para saimo. Nag-say ko saimo nga naa koy gamay nga effort para saimo. You know man, babyy, nga mahina ko pag-abot sa handwriting, babyy ko, pero gi-paagi nalang nako diri nga skills nako, babyy, sa akong nabal-an po. Then I hope ma-appreciate nimo gamay lang.

Babyy, sorry for everything I made for you, baby. Sorry sa akong mga nabuhat nga mali, baby. I will be better for you, baby. I love you so much. Babyy, it's been 1 year and 3 months na ta, then mo 4 months na karong 28 baby. I hope, baby, nga mag-grow, mag-improve, ma-healthy pa atong relationship, baby. More years to come, baby. I will promise to myself nga ikaw na jud akong ma-asawa, wala nay lain pa.

And babyy, sorry sa akong mga mali nga nangabuhat saimo, baby. I hope dili ka sumhan sa akoa ug dili ka magbag-o tungod sa akong binuhatan nga mali tanan, baby. I'm so sorryyy, babyy. I loveee youuu so muchhh, babyy. More Valentine’s, Girlfriend Day, Mother’s Day, bisag dili pa ka nako mama, puhon na na, or what, baby. Padayon lang dayon ko sa mga buhatunon nga angay buhatun, babyy.

I think that's all, babyy. Nalimot lang kog ingon sa uban, so sunod napod to. I loveee youuu so muchhh, babyy ko. Mwamwamwaa 😚😚💗
Babyy, 

will you be my Valentine, baby?

Forever yours, tonny
    </div>

    <!-- Checkboxes -->
    <div class="choices">
        <label>
            <input type="checkbox" id="correct">
            Correct 💚
        </label>

        <label>
            <input type="checkbox" id="wrong">
            Wrong ❌
        </label>
    </div>

    <div class="footer">
        Love always chooses the right answer ✨
    </div>

</div>

<script>
    const wrongBox = document.getElementById("wrong");

    wrongBox.addEventListener("click", function (event) {
        event.preventDefault();
        wrongBox.checked = false;
    });
</script>

</body>
</html>
