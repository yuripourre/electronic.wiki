Using a [voltage divider](http://en.wikipedia.org/wiki/Voltage_divider) to reach 3.3v from 5v.

It's easy to make but not so stable (voltage may drop depends on consumption).

Based on [www.alfonsomartone.itb.it/moisxc.html](www.alfonsomartone.itb.it/moisxc.html):

![http://www.alfonsomartone.itb.it/peovjb.jpg](http://www.alfonsomartone.itb.it/peovjb.jpg)

We have `c/x = (a+b)/b`
  `c = voltage (v)`
  `x = final voltage (v)`
  `a = resistance (KΩ)`
  `b = resistance (KΩ)`

##### Supposing we want to reach 3.3v from 5v(USB) and we have a 10kΩ resistor.

So, `c = 5`, `x = 3.3`, and `a = 10`;

Using `c/x = (a+b)/b` , we have:
```
 5/3.3 = (a+10)/10   =>
 1.5151 = (a+10)/10  =>
 15.1 = 10+a         =>

 a = 5.1kΩ
```

With two resistors one with 10kΩ and another with 5.1kΩ we can reach 3.3v from 5v.


