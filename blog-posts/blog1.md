<style>
  .clippy-note {
    display: flex;
    flex-wrap: nowrap;
    align-items: flex-end;
    gap: 20px;
    max-width: 900px;
    margin: 36px 0;
  }

  /* Mascot stage: fixed width so it stays beside the bubble */
  .clippy-note__stage {
    position: relative;
    flex: 0 0 170px;
    width: 170px;
    height: 170px;
    display: flex;
    align-items: flex-end;
    justify-content: center;
  }

  .clippy-note__stage::before {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: 50%;
    background:
      radial-gradient(
        circle at 50% 38%,
        rgba(105, 13, 21, 0.48) 0%,
        rgba(48, 5, 10, 0.3) 48%,
        rgba(0, 0, 0, 0) 72%
      );
    box-shadow:
      inset 0 0 0 1px rgba(122, 0, 20, 0.3),
      inset 0 0 22px rgba(0, 0, 0, 0.55);
  }

  .clippy-note__mascot {
    position: relative;
    width: 158px;
    height: 158px;
    object-fit: contain;
    display: block;
    margin: 0;

    /* Slightly stronger inner rim: muted rose, not neon */
    filter:
      drop-shadow(0 2px 1px rgba(0, 0, 0, 0.72))
      drop-shadow(0 0 1px rgba(255, 205, 210, 0.38))
      drop-shadow(0 0 2px rgba(255, 160, 170, 0.16))
      drop-shadow(0 0 10px rgba(122, 0, 20, 0.38));

    animation: clippy-bob 5.5s ease-in-out infinite;
  }

  @keyframes clippy-bob {
    0%,
    100% {
      transform: translateY(0);
      filter:
        drop-shadow(0 2px 1px rgba(0, 0, 0, 0.72))
        drop-shadow(0 0 1px rgba(255, 205, 210, 0.34))
        drop-shadow(0 0 2px rgba(255, 160, 170, 0.13))
        drop-shadow(0 0 9px rgba(122, 0, 20, 0.34));
    }

    50% {
      transform: translateY(-4px);
      filter:
        drop-shadow(0 3px 1px rgba(0, 0, 0, 0.72))
        drop-shadow(0 0 1px rgba(255, 205, 210, 0.42))
        drop-shadow(0 0 2px rgba(255, 160, 170, 0.18))
        drop-shadow(0 0 12px rgba(122, 0, 20, 0.42));
    }
  }

  /* Fancy but grounded retro bubble */
  .clippy-note__bubble {
    position: relative;
    flex: 1 1 auto;
    min-width: 0;
    max-width: 800px;
    margin: 0;
    padding: 18px 22px 19px;

    color: #d9bcbf;
    background:
      linear-gradient(180deg, #140205 0%, #0b0001 55%, #070000 100%);
    border: 1px solid #6b0d17;
    border-radius: 2px;

    font-family: "PxPlusRainbow100", "FixedSys", "IBM3xalt2", monospace;
    box-shadow:
      inset 0 0 0 1px rgba(122, 0, 20, 0.26),
      inset 0 1px 0 rgba(255, 255, 255, 0.04),
      inset 0 -12px 22px rgba(0, 0, 0, 0.35),
      0 3px 14px rgba(0, 0, 0, 0.6);
  }

  /* Fine CRT texture */
  .clippy-note__bubble::before {
    content: "";
    position: absolute;
    inset: 0;
    pointer-events: none;
    background:
      repeating-linear-gradient(
        to bottom,
        rgba(255, 255, 255, 0.018) 0 1px,
        transparent 1px 3px
      ),
      linear-gradient(
        120deg,
        rgba(255, 255, 255, 0.025) 0%,
        transparent 28%,
        transparent 72%,
        rgba(122, 0, 20, 0.05) 100%
      );
  }

  /* Restrained speech tail */
  .clippy-note__bubble::after {
    content: "";
    position: absolute;
    left: -9px;
    bottom: 28px;
    width: 0;
    height: 0;
    border-top: 7px solid transparent;
    border-bottom: 7px solid transparent;
    border-right: 9px solid #6b0d17;
  }

  .clippy-note__title {
    display: block;
    margin: 0 0 10px;
    padding-bottom: 7px;
    border-bottom: 1px solid rgba(122, 0, 20, 0.35);

    color: #bb3743;
    font-family: "FixedSys", "IBM3xalt2", monospace;
    font-size: 12px;
    line-height: 1;
    letter-spacing: 0.2em;
    text-transform: uppercase;
  }

  .clippy-note__text {
    margin: 0;
    color: #d9bcbf;
    font-family: "Cordata", "PxPlusRainbow100", monospace;
    font-size: 16px;
    line-height: 1.7;
  }

  .clippy-note__text strong,
  .clippy-note__text b {
    color: #d24653;
    font-family: "IBM3xalt2", "FixedSys", monospace;
    font-weight: normal;
  }
  /* Removes the global post-image frame */
.clippy-note .clippy-note__mascot {
  border: 0 !important;
  border-radius: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  outline: none !important;

  width: 158px;
  height: 158px;
  max-width: 158px;
  max-height: 158px;
  object-fit: contain;
  display: block;
  margin: 0;

  /* Same grounded mascot effect as the video */
  filter:
    drop-shadow(0 2px 1px rgba(0, 0, 0, 0.72))
    drop-shadow(0 0 1px rgba(255, 205, 210, 0.38))
    drop-shadow(0 0 2px rgba(255, 160, 170, 0.16))
    drop-shadow(0 0 10px rgba(122, 0, 20, 0.38));
}

/* Keeps the image beside the bubble */
.clippy-note .clippy-note__stage {
  flex: 0 0 170px;
  width: 170px;
  height: 170px;
  display: flex;
  align-items: flex-end;
  justify-content: center;
}

  @media (max-width: 620px) {
    .clippy-note {
      align-items: flex-start;
      gap: 12px;
    }

    .clippy-note__stage {
      flex: 0 0 120px;
      width: 120px;
      height: 120px;
    }

    .clippy-note__mascot {
      width: 112px;
      height: 112px;
    }

    .clippy-note__bubble::after {
      left: -7px;
      bottom: 30px;
      border-top-width: 5px;
      border-bottom-width: 5px;
      border-right-width: 7px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .clippy-note__mascot {
      animation: none;
    }
  }
  
  /* =========================================
   PHONE ASTROLOGY — LARGE, NO BUBBLE
   ========================================= */

.clippy-note--solo {
  justify-content: center;
  margin: 44px 0;
}

.clippy-note--solo .clippy-note__stage {
  flex: 0 0 500px;
  width: 500px;
  height: 500px;
  align-items: center;
  justify-content: center;
}

.clippy-note--solo .clippy-note__mascot {
  width: 500px;
  height: 500px;
  max-width: 500px;
  max-height: 500px;
}

@media (max-width: 700px) {
  .clippy-note--solo .clippy-note__stage {
    flex: 0 0 280px;
    width: 280px;
    height: 280px;
  }

  .clippy-note--solo .clippy-note__mascot {
    width: 250px;
    height: 250px;
    max-width: 250px;
    max-height: 250px;
  }
}
/* Text beside the large phone astrology image */
.clippy-note--solo {
  justify-content: flex-start;
  max-width: 100%;
}

.clippy-note--solo .clippy-note__stage {
  flex: 0 0 420px;
  width: 420px;
  height: 420px;
}

.clippy-note--solo .clippy-note__side-text {
  flex: 1 1 auto;
  min-width: 0;
  max-width: none;
  align-self: center;
  padding: 0 8px 0 12px;
}

.clippy-note--solo .clippy-note__side-text p {
  margin: 0;
  max-width: none;
  color: #910f1c;
  font-family: "IBM3xalt2", "Px437_IBM_Model3x_Alt2", monospace;
  font-size: 17px;
  line-height: 1.75;
}

.clippy-note--solo .clippy-note__side-text strong,
.clippy-note--solo .clippy-note__side-text b {
  color: #d62a3b;
  font-family: "IBM3xalt2", "FixedSys", monospace;
  font-weight: normal;
}

/* Mobile: stack vertically */
@media (max-width: 860px) {
  .clippy-note--solo {
    flex-wrap: wrap;
    justify-content: center;
  }

  .clippy-note--solo .clippy-note__stage {
    flex: 0 0 280px;
    width: 280px;
    height: 280px;
  }

  .clippy-note--solo .clippy-note__side-text {
    flex: 1 1 100%;
    max-width: 620px;
    text-align: center;
  }
}
  
</style>

<div class="post-header-image">
<div class="tv-effect">
  <img src="/Images/posts-img/20.webp" alt="Post header image">
</div>
</div>
# VOID PRESENTS...

<p>Many people hearing about demons or demonology get scared. In reality working with demons doesn't need to mean anything fancy or otherwordly. In this post we will discuss archetypal and ritualistic work with demons, and how to use demon magick in order to achieve your desired results, in a way that is practical and effective.</p>
<p>First concept You should be familiar with while learning about any occult, esoteric or spiritual subject is "magickal thinking". Magical thinking is when You take certain ideas too far and start living Your life on a fantasy and sci-fi high. We are not gonna do this here. Working with demons, doesn't mean transissioning your life into Demon Slayer universe. While working with any occultistic and esoteric topic, you take responsibility for yourself and You own mental health.<br>

<div class="clippy-note">
  <div class="clippy-note__stage">
    <video
      class="clippy-note__mascot"
      src="/Animations/plushie_wave_alpha.webm"
      autoplay
      muted
      loop
      playsinline
    ></video>
  </div>

  <div class="clippy-note__bubble">
    <span class="clippy-note__title">sources</span>
    <p class="clippy-note__text">
      First source of demon magick and demonology can be found in The grimoires of Goetia, written by King Salomon. Which is the first source any serious practicioner should be familiar with when it comes to demonology.
    </p>
  </div>
</div>

In any serious magickal practice, it is the magician's highest responsibility to stay self responsible and disciplined. Equally, any self respectable magician understands that his magical craft doesn't depend on any entity or practice, but most importanty his commitment and will. Depending desperately on any entity or practice is one of the worst magickal and spirtual approaches. There is 2 types of desperacy. One makes You grab onto any relief, and the other - makes You create Your own change. Choosing the second is where power and stability lies.<br>
Demonology, similarly to ritual magick, is much more centered around succeful implementation, rather than theatrical blood sacrifices. Anyone who thinks that magick or demonology or occultistic practices are centered around performative obscurity, should take a second look on where this idea comes from, which is most likely mainstream media.<br>
It also needs to be mentioned, that anything is this world, which promises "fast & easy", is not trustworthy or truly effective. Regardless if we talk about manifestation, magick, witchcraft or any other technique which is suppoused to help you achieve your goals, we need to remmeber that they still requiere proper attitude and commitment. Anyone who represents those practices as a fast solution to fix your life overnight, is either uneducated or tries to attract desperate crowd for either money or clout, and should be dismissed. That's also the main reason why "manifestation" has grown very popular over the last years on social media. It makes people feel good and hopeful, but most people don't actually explain manifestation in a way that is true or effective, it's just hopeful... Equally, It's also your responsibility as a practicioner to take accountibility for what you fall for. Self awareness is crusial for any spiritual practice.<br>
That being said, even demonology requieres a certain level of commitment from you. Lucky for you, in this post every tool will be presented to you clearly. It is left to you, to not dismiss it. I decided to write this article in a direct tone, because I have no reason to delude You. I have used this exact approach to achieve things in my own Life. The effectiveness of what You do, depends largrly on your attitude and strengh of character, which is something no one can sell to you, or give you. Point of magick, is realizing that everything, does in fact, depend on You, and no magick ritual, and no demon, can give you this sort of self accountibility. Magick, means being a director of will - where the will was always yours to begin with, and the direction is what You choose for yourself.<br>
By working with demons, you don't give away the responsibility to them. You are directing an energy into what You wanna achieve.</p>

<h2>STRUCTURE</h2>
<p>I have divided demon work into two sections. One of them is archetypal work with demons, which is heavily focused on attitude, visualization and mentality, rather than ritualistic magick - do not get fooled - this part is stand-alone, You can focus on it solely, without approaching ritualistic work - contrary, this part should be done along-side ritualistic magick, and never skipped.<br>
Archetypal work with demons, isn't about making literal satanistic pacts. It's mainly about embodying their energy.<br>
Let's illustrate it.<br>
In Goetia - a clasic demonology source - there are 72 demons. Each corresponds to a specific symbolism. For example demon "Bune" corresponds to wealth and bussiness. Another demon called "Belial" corresponds to freedom and independence from power structures.<br>
Working with demons, angels, dieties, Gods, holy firgues, is working with archetypes.<br>
Figures like Jesus, Satan, Zeus, Buddha, Archangels - represent a symbol. Those symbols correspond with our psychology and subconscious.<br>
Real entity and an archetype, are both a part of one thing. One not less real than the other.<br>
It's important to grasp this concept, to not fall into "magical thinking".
(as said before, Magical thinking happens when You take a belief too literally, and start living in a different nation. Imagi-nation...)<br>
Working with entities is a tool. It's for You to benefit from, not the other way around. It's the act of believing that holds power, not the belief itself. In classic demonology sources, You'll find, that working with demons happens through God. Using the creator - The Consciousness - as a medium. Not working or worshipping demons directly.<br>

<h2>WHY DEMONS ?</h2>
<p>In general spirituality, be it hollistic belief systems or religion, pain and darker side of our persona, is usually something we dismiss, shame, hide or "accept" - but never something we use or alchemize. Demonology and magick is one few practices that understands that pain and suffering is a tool for enlightement. When we think of so called "enlightment" or strong human states, we think of happiness, meditation or even sex, but we forget about the saints which met God through suffering. Pain and suffering is not something to be ashamed about, because it's a big part of life and who we are, and most importantly it's something to be used. Energy cannot be deleted, according to physics. You cannot hide Your pain untill it doesn't exist. It will be there untill you alchemize it. Demonology is a tool for that.<br>
Our subconscious communicates on basis of symbolism, and demon is one of the most primal subconscious systems. You don't control your demons by running away from them, You do it by facing them. Demonic work is for those who need their pain to carry them forward, not weight them down in a place of learned numbness.<br>
 </p>


<h1>WORKING WITH DEMONS</h1>
      <h3 style="margin:0;">Below I described how to work with demonic archetypes in order to manifest Your life into order, or attain specific results.</h3>
<div class="clear-float"></div>

<table>
  <td><img src="/Images/posts-img/void3-1.webp" alt="Alt text" width="900"></td>
    <td valign="top">
        <h2>STEP 1: Pick Your Demon</h2>
        <p style="margin:0;">In Goetia there is 72 demons You can choose and pick from. Other demonic entities exist beyond that, if You want to research further.<br>
        Goetia is a great starting point, since it includes descriptions of demons - this and other sources can provide You with a lot of information about how to work with them - what plants, planets, hours, objects, metals, resonate with them. It's good to focus on one, max three demons. You can align Your practice and the way You communicate with them, based on Your relationship to them. There is many sources available, nontheless I recommend the original "Goetia: The Lesser Key of Salomon The King" or re-translations of this book with comments.<br>
        Choose a demon You resonate with, or a demon that corresponds to Your goals.<br>
Important thing about demons, is that they have assigned <strong>SIGILS<strong>. Sigils are a symbol representing a demon, that can be used to call upon them or in rituals. They are crucial in later steps, so make sure to get accustomed with Your demon's sigil.
</p>
    </td>
  </tr>
</table>
<table>
  <td><img src="/Images/posts-img/void3-2.webp" alt="Alt text" width="900"></td>
    <td valign="top">
<h2>STEP 2: Connect to Your Demon</h2>
<p>After You picked You demon, it would be wise to get to know them. Read at least the basics of their lore. What plants and offerings resonate with them ? You can even align your practices with planetary days and hours that align with that demon. You should also figure out <strong>how do You connect with their energy</strong>? If it's a demon related to money and luxury, how will You connect with that energy and that demon ? Do You have specific music that reminds You of riches ? Do You have an expensive feeling jacket that makes You feel good ?<br>
If It's a demon You call upon to improve your confidence and initiative taking in life, how will You connect to that energy ? Is it again music, a specific place that makes You feel more at ease, an activity that makes You feel like Yourself ? All of those will be personal to You, and the more You personalize it, the better it will work.<br>
Point is, to personalize your demonic work to who You are. It's not supposed to be a theatrical show, It's supposed to be a part of who You are and Your life.<br>
I recommend taking a bit of time to really spend with that energy. It can be as silly as laying in bed, listening to music and focusing on the demonic archetype, 1 hour before sleep. It's just important to  make it an intentional time, where You rrlaly wanna connect to your demon. Its gonna be necessary, as we proceed to the next step.
</p>
</td>
  </tr>
</table>
<table>
  <td><img src="/Images/posts-img/void3-3.webp" alt="Alt text" width="900"></td>
    <td valign="top">
<h2>STEP 3: Visualizing Your Demon</h2>
<p>Visualization is an important step in connecting to Your chosen demonic archetype. It helps You talk to them and embody them, and those two things are crucial in order to start feeling their energies act out in your life. 
I recommend that while You do the previous step of connecting to demonic archetypes and their energies, you do the second step at the same time.<br>
You can use Your imagination to visualize demonic flames where the demon's sigil appears. This will symbolize the beginning of your communication seance with the demon if archetype. 
Now imagine the demon appearing on their sigil.
Try to imagine your demon. How do they look like, feel like, how do they carry themselves, what's their expression, how does their presence feel like ?<br>
Talking to Your demon is necessary to convey your determination and intention.<br>
Why would a demon care to help You or lend you their support, if you're not ready for it, or don't posses what it takes to truly embody their image ?
Why would a demon like Belial help You break free or be in power, if You don't have the courage to take the opportunities, even if he would send them your way ?<br>
Your biggest task here is to convince your demon with blearing conviction that you are worthy of their support, and ready to take action on their behalf, because by working with a demonic archetype, you embark on a task of representing their image in your life, in one way or another. The question is, are you confident that what you want is genuiene enough, for you to be capable of commitment to all uncomfortable changes that come with it ? Are You capable of convincing your demon of your genuinity?
Are You capable of convincing ... yourself of Your genuinity? <br>
I would like to exaggerate here the need for display of character and determination in this and any other type of manifestation. What matters most here, is being ready, and being fully serious about what You wanna accomplish. Manifestation is not a wishlist on a amazon, where you save the products and wait for them to magically appear by your doors. You take full responsibility of the process that is going to unfold, because its you who manifests, and you who does the energy manipulation in your reality, THROUGH manifestation techniques.<br>
Coming back to the step 3, visualize the demonic archetype appearing and really feel their presence and attitude.</p>
</td>
  </tr>
</table>
<table>
  <td><img src="/Images/posts-img/void3-4.webp" alt="Alt text" width="2500"></td>
    <td valign="top">
<h2>STEP 4: Engage and observe</h2>
<p>It is important that at this stage, You are fully emotionally engaged into the process of connecting with Your demonic archetype. You can talk to them, allow them to speak to you (through your subconscious mind, not necessarily literally), and emotionally react to them. Do not take this process lightly, your genuiene engagement is the whole point of doing this. You can treat your demonic archetype as a friend, mentor, or whatever suits you and makes You feel open to them.<br>
Now comes the time when You start communicating with them intentionally and stating your intentions. Talk to them (In your head or orally). Bring out your genuine willingness to take action on what you wish to create in your life, talk about your readiness, ask for guidance and mentorship in their area of expertise. Convince them of your commitment to the cause. Confide in them.<br>
You know that You're doing it right, when you are truly emotionally engaged, and the way you communicate with them, the way you speak, is emotionally charged, and your speech is natural, as though You're talking with a real being. There's no room for shyness here, or self consciousness.<br>
Now comes time for something important. When You truly engage and start communicating with Your demonic archetype, after you spend enough of time in this meditation and communication with them, You may begin to sense certain things, that may be seemingly unrelated. You may suddenly feel the need to do something, to pick up a hobby, to change a hairstyle, to go for a run, to learn a particular skill, meet with someone. Whatever it is, its important to keep note of those impressions. Feel also free to fantasize while communicating with your demonic archetype. Feel free to imagine Yourself as You wish to be, and truly feel it. Smile at it. Let it come fully to you. I would say, go wild with it. You may even decide to communicate even more deeply woth your demonic archetype and decide to let them show You something subconscious. Don't be afraid to engage with your demon, let them take You underground, let them speak, let them show You things. Ask them questions of whatever kind. Let them show You visions. It may after all just be subconscious rumble, but maybe its that subconscious rumble that does a lot of work in the background.<b> 
Save Your impressions, and follow what feels good about them. Its you embodying the demonic archetype and resembling it more in your life, and thus inviting their energy and support.</p>
</td>
  </tr>
</table>
<table>
 <td><img src="/Images/posts-img/24.webp" alt="Alt text" width="900"></td>
    <td valign="top">
<h2>STEP 5:Sacrifice</h2>
Although this is not gonna be a blood sacrifice (albeit it can be), sacrifice is an extremely important element of what we are doing. <br>
The sacrifice in this case is going to be<br> <strong>ACTION<br>
If you're not ready to act, don't even start !
Your action is gonna be a supreme sacrifice and poof of devotion to your demon ! ACT, ACT, ACT !</strong><br>
Second of all, perform intentional, symbolic and meaningful sacrifices. In my case, I decided to pierce my own ear as a symbol of XYZ. I'm already accustomed to piercing myself, and piercings are a part of myself, so this is purely an example, and You need to choose something that will work for you, and that feels GREAT for YOU (But I admit that the pain and blood definitely puts an interesting elemnt to it). Point is, aim high. Make sure that your sacrifice isn't mediocre, and it feels truly meaningful and grand. Be honest with yourself. Exiting out of your comfort zone IS the entire point here - chances are the more uncomfortable it feels, the higher of a price you pay for it, the better it's gonna work.<br>
It's extremely important to clarify here, that this step is essencial and crucial,a nd the more YOu engage Yourself in it, the better the result.<br>
It is also absolutely not suppoused to be a theatrical performance, because it's Your intention and engagement into this act that makes it successfull. Do something You really feel drawn to do, something that comes as a price for you, something that requieres courage, but at the same time is a milestone for You. It's not about doing nonsensical things, like causing Yourself pain on purpose for a demonic ritual, and drawing pentagrams with Your blood. It's about charged, meaningfull and couragous action, that goes outside of what you're usually willing to do.</p>
</td>
  </tr>
</table>
<div class="tv-effect">
<img src="/Images/posts-img/19.webp" alt="Alt text" width="1700">
</div>
<h1>RITUALISTIC WORK WITH DEMONS</h1>
<p>Now we move into the part of this article where I will explain how to work with demons in a more tangible and ritualistic way. Some of You may wish to stick only to the previous steps, and You are free to do so. What I will describe below, still isn't meant for physical contact with an entity, so You are welcomed to do those steps to aid Your manifestation. I believe doing those steps is sitll important, just as previous steps, but they focus more on actual magick and technical aspect of working with demons. Let's get to it !</p>
<p>Working with demons can take many forms, and in terms of archetypal work You are free to be creative. If You wanna approach the subject seriously, I highly recommend getting accustomed with basic literature like "Goetia: The Lesser Key of Salomon The King" or "The Book of Abramelin".I also recommend the book "A Modern Goetic Grimoire" by Rufus Opus, and since demonic work is related to magickal and occultistic practices, I also recommend the literature of Aleister Crowley, and related</p>

<h1>BUILDING A SPIRIT VESSEL</h1>
<p>We are gonna use a spirit vessle to keep our demon in it. I like to see it as a way to give your demon space in your physical sourroundings, give them offerings, and energy to feed on. The spirit vessle I made for demons is inspired by African traditions, but rituals we are gonna use, are gonna be based on more common magickal practices. What I do falls into the area of chaos magick, I do things intentionally and sometimes choose what I do based on my intuition. You are free to modify what I do. Here is a step by step instructions of how to build Your own spirit vessle:</p>

<table>
<td><img src="/Images/posts-img/1.webp" alt="Alt text" width="200"></td>
<td valign="top">
        <h2>BRASS VESSEL</h2>
        <p style="margin:0;"> Upon doing some research, I discovered that using a brass vessel is the best choice for spirit vessel. It's also used in African spirit keeping traditions. If You don't have brass, aim at copper. Lastly, check also the metals that correspond to your chosen demon, you can use those too.
</p>
    </td>
  </tr>
</table>
<table>
<td><img src="/Images/posts-img/8.webp" alt="Alt text" width="200"></td>
<td valign="top">
        <h2>CHOICE OF VESSEL</h2>
        <p style="margin:0;"> There's not a lot of restriction about what kind of a vessel a spirit vessel should be, but it is rather recommended that has a closing lid, to keep the entity closed in it (Although some argue that keeping the lid open is better, since it allows the spirit to actually do some work).<br>
        I have chosen, ironically, a church ciborium, because that's what I had at hand (don't ask). It is also made of brass/copper under the gold coating, and gold works great, since my demon of choice for this vessel was Duke Bune.
</p>
    </td>
  </tr>
</table>
<table>
<td><img src="/Images/posts-img/2.webp" alt="Alt text" width="600"></td>
<td valign="top">
        <h2>PREPARATION OF THE VESSEL</h2>
        <p style="margin:0;"> Preparing the vessel is a very important step. To do this, You will perform at least two rituals.<br>
        Ingridients: water, salt, your spirit vessel, vessel for water. I additionally recommend also an incense/ritual knife, and a white candle with the hebrew "ADONAI" engraved on it.
        RITUAL INITIATION: You are gonna perform LRP (Lesser Ritual of the Pentagram). I will not descibe it here, since it is already well documented, on a YouTube channel "Lifting The Lamp". Practice it before properly, so You can do it smoothly for the ritual.<br>
        *<br>
        After You perform the ritual, You are gonna open a magick circle - protected circle in which You are going to perform the preparation of the vessel. Your ingridients for the ritual should already be gathered in one spot, where that circle is going to be.<br>
        1. Stand outside of the circle You are going to make. (Optionally, light the white ADONAI candle You made beforehand, keep it in the circle)<br>
        2. Point your finger/incense/knife to the direction of the circle. Say:<br>"In the name of ADONAI, Michael, Gabriel, Raphael and Uriel, I open the magick cirle, in their name and their protection"<br>(This is exameplary, You can find better invocations online, but calling out Adonai and four archangels will suffice).<br>
        As You say those words, draw the circle on the floor where the magick circle will be. Optionally, you can do it with a lighten up incense, or even use salt to draw it.<br>
        3. Enter the circle.<br>
        RITUAL 1: In this ritual, you need to prepare "holy water". To do this, prepare water and salt. Youre going to cleanse first the vessel You prepared for the holy water. You can use sage, incense, or whatever else You have at hand. You can say: "In the name of Adonai, I cleanse this vessel of all inpurity".<br>
        After You have cleansed the vessel, intentionally pour water into it, and some salt. As You mix it, speak out again Your intention. You can say: "In the name of Adonai I create this holy water. May it cleanse everything it touches of its inpurity and protect in Adonai's name. So shall it be, by the power of Michael, Gabriel, Raphael and Uriel".<br>
        Your holy water is ready. Optionally, You can also cleanse it under the flame of Adonai's candle, if You made one.<br>
        RITUAL 2: Now take Your spirit vessel. It should already be physically clean, or You can clean it while performing the ritual.<br>
        Now perform similar steps as in Ritual#1. Splash You spirit vessel (lightly), with the holy water You just made. Say <strong>with conviction</strong>: "I banish all impurity off this vessel in the name of Adonai, Michael, Gabriel, Raphael and Uriel!"<br>
        Now Your Vessel is finished.<br>
        Optional: I highly recommend marking your vessel with protective signs ! You can write it on a strip of paper (See photo), and stick it on the vessel, or draw it directly on it. You can include things like "Adonai" in hebrew, sigils of four archangels, your personal sigil, pentagram, your intention, and You can also include Your demon's name or sigil.<br>
        Now Your vessel is truly ready. You can now close the magick circle, the same way You opened it;Exit the circle, and say: "I close this magick circle in the name of [...]". You can keep the rest of Your holy water in a closed container, in a protected space. You can finish by performing another LRP.</p>
</p>
    </td>
  </tr>
</table>
</table>
<table>
<td><img src="/Images/posts-img/9.webp" alt="Alt text" width="600"></td>
<td valign="top">
        <h2>GATHERING SYMBOLIC OFFERINGS</h2>
        <p style="margin:0;"> It's time to prepare the symbolic ingridients You're gonna put in your vessel. As I mentioned before, I like to see it, as building a home for the demon, and also what he is gonna feed off. I recommend that you pick your ingridients according to what Your demon likes. There's many sources that list demon's resonant metals/plants, etc., including books.<br>You will also pick Your ingridients based on what is your goal with the demon. Ex.: self love - red, rose, pink; protection- lilac, purple, black, obsidian;...You can also have a look at the book Liber 777 by Aleister Crowley, which is a system of mystical symbolism, and lists out relevant things. <br>
        You can also put in it things that You find worthy, like an offering; Something pretty, like a healthy or beautiful plant for example.</p>
    </td>
  </tr>
</table>
<table>
<td><img src="/Images/posts-img/4.webp" alt="Alt text" width="400"></td>
<td><img src="/Images/posts-img/7.webp" alt="Alt text" width="400"></td>
<td valign="top">
        <h2>EXAMPLE OF VESSLE BUILDING</h2>
        <p style="margin:0;"> In this particular vessel, for Duke Bune (who is a demon of general wealth, prosperity and bussiness), I picked a brass/copper, gold coated vessel with a lid. It includes a stripe of protective signs around it.<br>
        I started out by laying soil on the bottom of it; Not just any soil, it was a soil digged from under an apple tree, symbolizing abundance, and roots in the soil symbolizing strong foundations.<br>
        I included couple of coins on the soil, symbolizing... well, money. And more importanty MONEY IN THE SOIL (Money tree, please ?)<br>
        I also picked out things from nature I found suiting, like orange flowers, since I assign orange to Duke Bune, and other flowers/plants/objects of suiting symbolism. Duke Bune is also known for liking raisins, so I made sure to include those as well.
</p>
    </td>
  </tr>
</table>
<table>
<td><img src="/Images/posts-img/6.webp" alt="Alt text" width="250"></td>
<td valign="top">
        <h2>SIGIL</h2>
        <p style="margin:0;"> You will also need Your demons sigil, either printed or drawn, or both. If Your demon has two known sigils or sisgnatures, use both. Sigil is innegotiable.<br>
        You can also include Your personal sigil(You can make it on Your own, it's like your personal symbol, Your visual signature, can be anything).<br>
        You can include Your written intention for why YOu're doing this/Your goal, as well.</p>
    </td>
  </tr>
</table>
<table>
<td><img src="/Images/posts-img/3.webp" alt="Alt text" width="600"></td>
<td valign="top">
        <h2>OPTIONAL: DNA</h2>
        <p style="margin:0;"> I find it an interesting practice to mix into spirit vessel Your DNA. Most would say blood is the best, but I think hair or nails come close to that. I personally included my blood on the reverse side of Bune's sigil, since as I mentioned I pierced my own ear, so I found the blood from that intentional action to be rich in value and intention.<br>
        Women can use menstrual blood.</p>
    </td>
  </tr>
</table>
<table>
<td><img src="/Images/posts-img/5.webp" alt="Alt text" width="300"></td>
<td valign="top">
        <h2>YOUR DEMON VESSEL IS FINISHED NOW.</h2>
    </td>
  </tr>
</table>

<h2>DEMON CONJURATION</h2>
<p>After Your vessel is complete, You should invite Your demon into it.<br>
As I mentioned before, the point of this post is not to make physical tengible contact with the demon, but rather work with it's support and with demonic archetypes. Thus how far You wanna go in conjuring Your demon, is your personal choice. Here is my example of what You can do. You are free to modify it according to Your needs:</p>
<h3>Inviting Your demon into the vessel</h3>
<p>To invite Your demon into the vessel, You can begin by performing the same LRP ritual as shown before, lightning your candle/incense and opening the magic circle. I also highly recommend getting a candle for YOur demon, which You are going to light every time You communicate with them - preferably in their resonant color and with their sigil/name written or engraved into the candle by You. You can also align this ritual to planetary days and hours that resonate with Your demon.<br>
After You performed all steps mentioned, including lightening Your demon's candle, You can begin to call upon them. Be in quiet and undisturbed space, and be fully present and engaged. 


<h2>FOR THE PEACE OF MIND</h2>
<img src="/Images/posts-img/void3-5.webp" class="float-left" alt="Alt text" width="50">
<p>As I understand the concerns of many people, and the overall impression the conecpt of a demon has, which is engraved in our minds since young, I prepared a couple of tips for those of You still want to try it. Here are a couple of mentions, to help You feel safer.<br>
1. Adonai = Conjuring and working with demons, as I mentioned before, is done best when doing it in the name of "God"/Creator. Adonai is a hebrew for "Lord/Master/ALmighty/God", and was seen in magickal practices for long time. I recommend using it to assert dominance, to call upon in rituals, and so on. I also recommend writting the hebrew version of it on sigils, vessels, candles and so on.<br> 
2. Confidence = Persuming that hypothetically we are talking about real demonic entities, they usually feed of or haunt people in low places, fearfull, mentally unstable. As long as You have confidence and are capable of keeping Yourself mentally stable, You will be fine. Trust in one's self is very important.<br> 
3. Treat demons as equal to you. Like people You would deal with on daily basis.You can be friends with them or tell them to piss off. They're not higher or lower. <br> 
4. LRP - whenever You feel unease, wanna cleanse Yourself or protect Yourself, Use the LRP.<br> 
5. Archangels = call upon four Archangels for protection: Michael, Gabriel, Raphael and Uriel. Draw their sigils for protection.<br> 
6.There exist sigils, pentegrams and similar, designed for demon's protection. As I mentioned before, if You are serious about performing ANY demon or magick rituals, please get acuainted with classic books on Goetia I mentioned earlier in my article.</p>
<div class="clear-float"></div>

<h2>MANIFESTATION TRAP</h2>
<p>There is a very common manifestation trap that many people fall into, and I have seen it happen almost every time.<br>
Whenever You try to bring something into Your reality, it often will really appear, and we will take it as fast as a won lotto ticket. And then year later, You're back again manifesting the same exact thing.<br>
This can be seen very clearly with manifesting love and relationships. Often we wanna manifest a partner, and whenever an opportunity arises, we hold onto that person, as though they are a gift from universe, untill we wake up few months later, realizing that this person was not that great as we made them out to be...<br>
Dont let this be You ! Usually this sort of thing happens to see if You're still unhealed.<br>
Always take the harder way. First manifestation is like a first pancake, it's supoused to be thrown away. It's to see if You have self respect, values, and learned from past mistakes. Don't take first escape route, just because You are desperate. Always take time to consider if the opportunity/person is a good choice for You, if You're not repeating mistakes. You're gonna be rewarded for having personal integrity. Don't hold onto thirst things that come, don't act desperate. Prove youself that YOu can make healthy decisions for yourself.</p>

<h2>THE END</h2>
<p>VOID is alway motivated to share grounded, sensible and valuable insight, which can help You rediscover spirituaity and metaphysical practices in a fascinating and practical way.<br>
You can support VOID's activity through a donation 
  <div class="clippy-note">
  <div class="clippy-note__stage">
    <video
      class="clippy-note__mascot"
      src="/Animations/plushie_wave_alpha.webm"
      autoplay
      muted
      loop
      playsinline
    ></video>
  </div>

  <div class="clippy-note__bubble">
    <span class="clippy-note__title">Donation</span>
    <p class="clippy-note__text">
      <a href="https://example.com">DONATE HERE (PayPal)</a>
    </p>
  </div>
</div>
or sharing VOID's content - WITH THE CHOSEN ONES OF COURSE !
Either way, the author will be thrilled. 
I hope You're aware that VOID also has it's own community on Stoat, where we work to build a strong community of individuals who take spirituality and self betterment in a serious way ! If You're one of us, we are waiting for You !
You can also watch VOID's videos on YouTube and {}.</p>
