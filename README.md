1 <!DOCTYPE html>

2<html lang="en">

3

4 <head>

5<meta charset="UTF-8">

6<meta name="viewport" content ="width=device-width, initial-scale=1.0">

7 <title>Happy Birthday Keshav
</title>

8

9<link rel="stylesheet" href ="style.css">

10

11 </head>

12

13 <script>

14window.addEventListener ("load", function () {
15let music = document .getElementById("bgMusic" );

16

17music.play().catch(() => {

18console.log("Autoplay blocked on mobile");

19

});

20 });

21 </script>

22 <body>

23 <!-- ♫ BACKGROUND MUSIC -->

24 <audio id="bgMusic" loop>

25<source src="music/song .mp3" type="audio/mpeg">

26 </audio>

27

28 <!-- PASSWORD PAGE

29

30<div id="passwordPage" class ="page>31

32

<img src="image/a.png" width ="400">

33

34

<h1> My Man's Birthday Surprise </h1>

35

36

<p>Enter Password</p>

37

38

<input type="password" id ="password" placeholder ="Password">

39

40<button onclick ="startSurprise()">

41Open Surprise

42</button>

43

44</div>

45

46<!-- BIRTHDAY PAGE --> 
47

48
<div id="birthdayPage" class ="page hidden">

49

50
<img src="image/b.png" width ="600">

51

52<h1> Happy Birthday Mr Keshav </h1>

53

54<p>

55I have a very special surprise for you!!

56

</p>

57

58<button onclick="nextPage()">

59Next →

60</button>
61

62</div>

63<!-- QUESTION PAGE

64

65>

66 <div id="questionPage" class ="page hidden">

67

68<img src="image/c.png" width ="500">

69

70<h2> Are You Ready For The Surprise?</h2>

71

72<button onclick ="showCountdown()">

73YES

74</button>

75

76<button onclick="alert ('Pretty Please ')">

77NO
78</button>
78
80</div>

81

82 <!-- COUNTDOWN PAGE -->

83

84<div id="countdownPage" class ="page hidden">

85

86<img src="image/d.png" width ="500">

87

88<h1 id="count">3</h1>

89

90</p> <p>Get Ready My Love

91

92</div>

93

94<!-- GIFT PAGE -->

95
96<div id="giftPage" class
97

98<img src="image/e.png" width ="520">

99

100<h2> Choose Your Gift </h2>

101

102<button onclick="showGift1()" >

103Gift 1

104</button>

105

106<button onclick="showGift2()" >

107Gift 2

108</button>

109

110<button onclick="showGift3()">
111Gift 3

112 </button>

113

114</div>

115

116<!--GIFT 1 PAGE -->

117

118<div id="gift1Page" class ="page hidden">

119

120<img src="image/f.png" width ="520">

121

122<h2>Our Memories</h2>

123

124<p>

125Every moment with you is special.

126</p>
127

128<button onclick="showGift2()" >

129Next →

130</button>

131

132 </div><!-- GIFT 2 PAGE -->

133

134<div id="gift2Page" class ="page hidden">

135

136<img src="image/g.png" width ="530">

137

138 <h2> Gift 2</h2>

139

140<p>

141You make every day brighter and every memory sweeter.

142</p>
143

144<button onclick="showGift3()" >

145 Next →

146</button>

147

148</div>

149

150<!--GIFT 3 PAGE -->

151

152<div id="gift3Page" class ="page hidden">

153

154<img src="image/h.png" width ="530">
155

156<h2> Gift 3 </h2>

157

158<p>

159Our journey together is my favourite story.

160</p>
161

162<button onclick="showLetter ()">

163Next →

164</button>

165

166</div>

167

168<!-- LETTER PAGE -->

169

170<div id="letterPage" class ="page hidden">

171

172<img src="image/i.png" width ="530">

173

174<h2> My Letter To You </h2>

175

176<p>
177 I love you enna saara <br><br>58

178

179You are the best. <br><br>

180

181I always want to be with you .<br><br>

182

183Thank you for loving me and caring for me so much.<br ><br>

184

185May God bless you with happiness, success and lots of love.<br><br>

186

187Happy Birthday My Love

188</p>

189

190<button onclick="showFinal()" >

191Continue
192</button>

193

194</div>

195

196<!-- FINAL PAGE -->

197

198<div id="finalPage" class ="page hidden">

199

200<h1>I LOVE YOU ENA SARA MR MERA PYARA BANDA BCHA</h1>

201

202<img src="image/k.png" width ="530">

203

204<p>

205Forever Yours, <br><br>

206 bchi

207</p>
208

209<img src="image/1.png" width ="530">

210

211<img src="image/m.png" width ="530">

212

213<i<img src="image/n.png" width="530">

214

215<button onclick="location .reload()">

216Replay Surprise

217</button>

218

219</div>

220

221<script src="script.js" ></script>

222
223 <!--♫MUSIC + SURPRISE CONTROL -->
224<script>

225function startSurprise () {

226// START MUSIC

227document.getElementById ("bgMusic").play();

228

229// YOUR OLD FUNCTION STILL RUNS

230checkPassword();

231 }

232</script>

233</body>

234</html>
