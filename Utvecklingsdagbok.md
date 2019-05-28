## 2019/05/28
Idag har jag skapat en desktop-version av sidan. Jag fick göra vissa ändringar jämfört med skissen, exempelvis på settings där det valda språket inte är större eftersom att jag inte orkar skriva JavaScript för det. Jag kunde även inte göra mycket med content-sidorna, då jag använde float:left på bilden för att få en radbrytande effekt, detta har som alltid med float:left lett till problem då jag inte har någon som helst aning om hur jag skulle få skissen att stämma utan att ha antingen mer JavaScript eller någon annan form av CSS för att radbryta text. Jag hade problem med scrollbaren, då den gjorde att man kunde scrolla i sidled, jag löste detta genom att sätta dess width till 0, och fiffla lite med overflow för body. Det som har gått bra är att ingenting verkar stå i lågor och det mesta verkar fungera som det ska, och eftersom att detta förmodligen är det sista tillfället jag har för att komplettera detta projekt finns det inte någonting jag skulle göra nästa gång. Skulle det ev. bli ett tillfälle till skulle det vara att finputsa vissa saker här och där.
***

## 2019/05/16
Idag har jag återigen försökt implementera bildinläsning, det gick inte, och verkar inte gå utan JQuery, för att kunna köra funktioner efter det att DOM-trädet lästs in. Jag har även upptäckt att någon form av width-statement ligger och spökar i desktopvy, sidans bredd är något större än fönstret. 
***

## 2019/05/12 (skriven retroaktivt)
Idag har jag färdigställt min mobile-version av sidan, och implementerat större delen av den funktionalitet som jag ville ha. Jag har haft stora problem och framgångar med JavaScript, då jag har hittat och löst problem för att implementera språk- och temainställningar som lagras i sessionsdata, eftersom att jag är osäker på lagstiftning kring kakor.
***

## 2019/05/09
Idag har jag fått min dropdown-meny att fungera, och påbörjat styling för min footer. Det var extremt svråt att få dropdownmenyn att passa på ett anständigt sätt, då den först tog mycket lång tid att komma fram efter det att man klickade på knappen för att få fram den. Det försökte jag lösa genom att använda position:relative och placera den inom headern, men detta ledde till att den stack ut från headerns nedre kant, eller hade samma problem som innan. Jag löste detta genom att bygga om min JavaScript helt och hållet, och beräknar tilldelar nu elementet höjd genom JavaScript, vilket kringgår problem som uppstod i SASS. Nästa gång skall jag bli klar med allt HTML-arbete, och majoriteten av mitt CSS-arbete.
***

## 2019/05/02
Idag har jag arbetat med HTML i form av ERB, CSS i form av SASS och lite JavaScript. Jag hade problem med min border till länkarna i min dropdown, då de legat över varandra, men jag löste detta genom att sätta en margin på mina list items istället för på länkarna i sig. Jag har även problem med att mitt JavaScript inte gör det jag vill att det skall göra, men det kommer att gå lätt att lösa. Nästa gång skall jag bli klar med min layout och grundläggande JavaScript.

***

## 2019/04/25
Idag har jag arbetat med att skissa sidor och valt tema samt skapat grundläggande mappar och filer. Jag har haft vissa problem med att komma på ett tema samt komma på hur jag skall kunna implementera funktionalitet av en tillfredsställande grad. Jag har valt att inkludera en bildbaserad sida på desktop eftersom att jag då kan anta att internethastigheter kommer att vara något snabbare, och för att jag då kan öva icke-synkroniserad bildinläsning. Jag har valt att använda SASS och ERB för att bygga sidan då jag känner mig mer bekväm med detta. Jag har även valt att jag skall implementera en inställningssida, för att kunna få sessions- eller kakbaserad information och lära mig mer om att använda den. Nästa gång skall jag försöka att bygga allt HTML och CSS för layouts.

***
