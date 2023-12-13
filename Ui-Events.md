link: [live pagina](https://nadirelm.github.io/fix-the-flow-ui-events/)

## Ui events
Bij deze opdracht ga ik het volgende doen in javascript. Ik ga met behulp van eventlisteners een click, double click, key down events maken. Ik ga ook devicemotion implementeren. 

## Click, double click en keydown
Met deze code heb ik ervoor gezorgd dat als er een click, double click of keydown wordt uitgevoerd de knop zelf van kleur veranderd door middel van het togglen van een class. Om de key toetewijzen heb ik de codes opgezocht, bijvoorbeeld dat keycode 71 G is. De code spreekt eigenlijk voor zich en comments zijn niet echt nodig.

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
