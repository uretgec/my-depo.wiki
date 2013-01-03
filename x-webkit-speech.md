- x-webkit-speech kodu Safari ve Google Chrome gibi webkit tarayıcılarda kullanabileceğiniz text inputuna sesinizi yazdırmanızı sağlar.

Demo adresi: http://blogs.sitepointstatic.com/examples/tech/speech-input/index.html
##En basit yolu:
    <input type="text" x-webkit-speech />

##XHTML Standardına göre:
    <input type="text" x-webkit-speech="x-webkit-speech" />

Uygun olmayan tarayıcılarda denetlemek için deneyebileceğiniz kod bloğu. Console.log ilede bu işlemi gerçekleştirebilirsiniz.
    
    if (document.createElement("input").webkitSpeech === undefined) {
	alert("Speech input is not supported in your browser.");
    }

#Stockoverflowda bulduğum bilgi: 
You can add some style to input::-webkit-input-speech-button, that's all you need.
example (http://stackoverflow.com/a/10982382) Link

    input::-webkit-input-speech-button {
      -webkit-appearance: none;width: 50px;height: 30px;background-color: #CCCCCC;
    }

*always add -webkit-appearance: none;

##Textarea Speech Rec Eklemek
HTML kodunda bir adet gizli input ekliyoruz. CSS ile inputu textareanın üzerine monte ediyoruz.

    <textarea id="txt"></textarea>
    <input x-webkit-speech id="mike"/>

Javascript kodu:

    var mike = document.getElementById('mike');
    mike.onfocus = mike.blur;
    mike.onwebkitspeechchange = function(e) {
        //console.log(e); // SpeechInputEvent
        document.getElementById('txt').value = mike.value;  
    };


Css kodu:

    #mike {
        font-size: 25px;
        width: 25px;
        height: 25px;
        cursor:pointer;
        border: none;
        position: absolute;
        margin-left: 5px;
        outline: none;
        background: transparent;
    }
    #txt {
        height: 150px;
        width: 150px;
    }


_Kaynak:_
* http://www.phpied.com/x-webkit-speech-input-and-textareas/
* http://www.sitepoint.com/html5-speech-input-fields/
* http://dvcs.w3.org/hg/speech-api/raw-file/tip/speechapi.html
* http://code.google.com/p/wami-recorder/ (Söylediklerinizi kaydetmek isterseniz.)
* http://slides.html5rocks.com/#flex-box-1
* http://blog.robinrizvi.info/?p=14
* http://www.labnol.org/software/add-speech-recognition-to-website/19989/