- x-webkit-speech kodu Safari ve Google Chrome gibi webkit tarayıcılarda kullanabileceğiniz text inputuna sesinizi yazdırmanızı sağlar.

Demo adresi: http://blogs.sitepointstatic.com/examples/tech/speech-input/index.html
##En basit yolu:
`<input type="text" x-webkit-speech />`

##XHTML Standardına göre:
`<input type="text" x-webkit-speech="x-webkit-speech" />`

Uygun olmayan tarayıcılarda denetlemek için deneyebileceğiniz kod bloğu. Console.log ilede bu işlemi gerçekleştirebilirsiniz.
`if (document.createElement("input").webkitSpeech === undefined) {
	alert("Speech input is not supported in your browser.");
}`

#Stockoverflowda bulduğum bilgi: 
You can add some style to input::-webkit-input-speech-button, that's all you need.
example (http://stackoverflow.com/a/10982382) Link
`
input::-webkit-input-speech-button {
  -webkit-appearance: none;width: 50px;height: 30px;background-color: #CCCCCC;
}`
*always add -webkit-appearance: none;

_Kaynak:_
* http://www.phpied.com/x-webkit-speech-input-and-textareas/
* http://www.sitepoint.com/html5-speech-input-fields/
* http://dvcs.w3.org/hg/speech-api/raw-file/tip/speechapi.html
* http://code.google.com/p/wami-recorder/ (Söylediklerinizi kaydetmek isterseniz.)
* http://slides.html5rocks.com/#flex-box-1