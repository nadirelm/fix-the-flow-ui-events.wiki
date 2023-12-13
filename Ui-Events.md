link: [live pagina](https://nadirelm.github.io/fix-the-flow-ui-events/)

## Schets
![IMG_8179](https://github.com/nadirelm/fix-the-flow-ui-events/assets/89882216/fe2ee026-9bf6-4d9b-9421-685066f9f5c1)

## Analyseren
Ik heb research gedaan op Google. Ik heb voornamelijk gekeken naar hoe DeviceMotionEvent() werkt en hoe ik die moet implementeren in mijn website. Ik heb het volgende gevonden dat mij heeft geholpen bij het meten van de x en y as:

[DeviceMotionEvent.acceleration](https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/acceleration) Read only
An object giving the acceleration of the device on the three axis X, Y and Z. Acceleration is expressed in [m/s²](https://en.wikipedia.org/wiki/Meter_per_second_squared).

[DeviceMotionEvent.accelerationIncludingGravity](https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/accelerationIncludingGravity) Read only
An object giving the acceleration of the device on the three axis X, Y and Z with the effect of gravity. Acceleration is expressed in [m/s²](https://en.wikipedia.org/wiki/Meter_per_second_squared).

[DeviceMotionEvent.rotationRate](https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/rotationRate) Read only
An object giving the rate of change of the device's orientation on the three orientation axis alpha, beta and gamma. Rotation rate is expressed in degrees per seconds.

[DeviceMotionEvent.interval](https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/interval) Read only
A number representing the interval of time, in milliseconds, at which data is obtained from the device.

**Mijn doel**
- Een werkende site waar de kleur wijzigd van de knop die word ingedrukt.
- MotionDevice implementeren in de site. en x en y cords weergeven.

## Ui events
Bij deze opdracht ga ik het volgende doen in javascript. Ik ga met behulp van eventlisteners een click, double click, key down events maken. Ik ga ook devicemotion implementeren. 

## Click, double click en keydown
Met deze code heb ik ervoor gezorgd dat als er een click, double click of keydown wordt uitgevoerd de knop zelf van kleur veranderd door middel van het togglen van een class. Om de key toetewijzen heb ik de codes opgezocht van de keys, bijvoorbeeld dat keycode 71 G is. De code spreekt eigenlijk voor zich en comments zijn niet echt nodig.

``` HTML
<button id="onClick">Click</button>
<button id="doubleClick">Double click</button>
<button id="keyDown">Key down [G]</button>
<button id="longPress">Long press</button>
```

JavaScript
``` JS
    const onClick = document.getElementById('onClick');
    const doubleClick = document.getElementById('doubleClick');
    const keyDown = document.getElementById('keyDown');

    onClick.addEventListener("click", function(){
        onClick.classList.toggle('green');
    })

    doubleClick.addEventListener("dblclick", function(){
        doubleClick.classList.toggle('green');
    })

    document.addEventListener('keydown', (e) => {
        e = e || window.event;
        if (e.keyCode === 71) {
            keyDown.classList.toggle('green');
        }
    })
```
## MotionDevice
Dit was de grootste uitdaging van de opdracht. De code vraagt eerst toestemming aan het apparaat voor zijn sensoren daarna toont die de x en y coordinaten in de html. Daarnaas heb ik de coordinaten afgerond op 1 decimaal met .toFixed(1).

HTML
``` HTML
<span id="accelerationCords"></span>

 <button id="requestDeviceMotion" class="device-motion">
   Device motion
 </button>
```
JavaScript
``` JS
    // check of pagina https is
    if ( location.protocol != "https:" ) {
        location.href = "https:" + window.location.href.substring( window.location.protocol.length );
    }
    function permission () {
        if ( typeof( DeviceMotionEvent ) !== "undefined" && typeof( DeviceMotionEvent.requestPermission ) === "function" ) {
            DeviceMotionEvent.requestPermission()
                .then( response => {
                    if ( response == "granted" ) {

                        // Weergeven in op site
                        window.addEventListener( "devicemotion", (e) => {
                            const x = e.rotationRate.beta.toFixed(1) + ' X';
                            const y = e.rotationRate.alpha.toFixed(1) + ' Y';
                            accelerationCords.innerHTML = x + " " + y;
                        })
                    }
                })
                .catch( console.error )
        } else {
            // Fout melding
            alert( "Jouw apparaat ondersteund deze functie niet." );
        }
    }
    // Toestemming vragen aan toestel voor gebruik sensoren.
    const btn = document.getElementById( "requestDeviceMotion" );
    btn.addEventListener( "click", permission );
```

## Testen
Screen van site:

<img width="672" alt="Scherm­afbeelding 2023-12-13 om 12 14 40" src="https://github.com/nadirelm/fix-the-flow-ui-events/assets/89882216/b62ffb8d-584a-45dc-ae1a-7976ffe30e00">

Screen op toestel die coordinates weergeeft:

![IMG_8178](https://github.com/nadirelm/fix-the-flow-ui-events/assets/89882216/39944853-f819-4753-a3fc-4ffd1445936a)
