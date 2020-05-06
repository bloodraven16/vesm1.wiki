
1 Skoðaðu Vélbúnaður og blink: Ladyada´s lesson 0, 1 og 2 og svaraðu eftirfarandi spurningum: (4%)
Hvað er þetta á Arduino og hlutverk þess (sjá mynd)? ARduino Uno
Þetta er 5V power supply, sem gefur rafmagn í hlutinn sem tengdur er við það.
Að hvaða leyti er gagnapinni 13 sérstakur í Arduino Uno?
Hann er digital og er notaður til að kveikja á led ljósum með því að nota high eða low
Hver er munurinn á digtial og analog input pinnum?
Digital er með 14 pinnum en analogin er með 6 pinnum
Hjá sumum digital pinnum er tilda merki (~) fyrir PWM. Hvað er e. Pulse Width Modulation (PWM) og fyrir hvað er það notað?
Það er aðferð til að lækka meðal strauminn í merkinu og er notað til að búa til riðstraum.

2 Pushbutton (Digital Input) í TinkerCad Projects (4%)
Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)?
Með því að tengja viðnám fyrir hnappinn í 5v í staðinn fyrir jörð þá myndi hægjast á ljósinu.
Af hverju þarf pinni 2 að vera tengdur við jörð?
Til að leyfa straumnum að fara eitthvert.
Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa 
stöðugt.
Ég tók tima contolerana út og setti báða built-in led í high

3 Potentiometer (Analog Input) í TinkerCad Projects (4%)
Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
ADC virkar þannig að það er system sem breytir analog merki yfir í digital merki.  Það er verið að vinna með Hz (rið)
Hvað gerist ef við tengjum digital skynjara við analog pinna?
Það breytir engu, ekkert gerist

4 Using the Serial Monitor í TinkerCad Projects (4%)
Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
Það þýðir að gildið 9600 er hraðinn sem fer til hraða breytunnar.  það er notað til að stilla hraðann á arduinoinum í bits, 9600 bits á sek. Þannig að ef þú hækkar tölurnar eykst hraðinn og ef þú lækkar tölurnar þá hægist á hraðanum.

5 Photoresistor (Analog Input) í TinkerCad Projects (4%)
Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?  analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
Færibreytur og gildin í map fallinu eru gildi sem þú getur hækkað og lækkað. Skrifar hliðstætt gildi (PWM-bylgju) í pinna. Hægt að nota til að kveikja á ljósdíóða í mismunandi birtustig eða keyra mótor á ýmsum hraða. Eftir símtal til analogWrite mun pinninn mynda stöðuga fermetrabylgju af tiltekinni skylduferli þar til næsta símtal í analogWrite (eða símtal til digitalRead eða digitalWrite á sama pinna). Tíðni PWM merkisins á flestum prjónum er um það bil 490 Hz. Á Uno og svipuðum spjöldum hafa pinnar 5 og 6 tíðni um það bil 980 Hz. Pinnar 3 og 11 á Leonardo hlaupa einnig á 980 Hz.
úttakið í analogWrite þarf að vera á bilinu 0-255 af því að digitalWrite er 8 bita og það hefur bara 256 breytur og því þarf úttakið að vera á bilinu 0-255.

6 Ultrasonic Distance Sensor í TinkerCad Projects (5%)
Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.
Ég tók output inches úr kóðanum og þá vinnur hann eingöngu með sentimetra
Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);
Timeout í þessu falli gefur fjölda millisekúndur sme bíða eftir því að púlsinn byrjar.  Hann getur því seinkað merkinu í þessu tilviki.

7 Project 6: Light Theremin (hátalari og ljósviðnám) í TinkerCad Projects (5%)
Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?
Duty cycle er ferill tíðninnar frá 0 upp í high niður í low og í 0.  Það tengist tíðni þannig að eftir því sem tíðnin er hærri því fleiri dutycycles verða.  
Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.
Það er hvað margir duty cycle eru á sekundu.    T.d. 1 dc /sek = 1 Hz  eða 50 dc /sek = 50 Hz
