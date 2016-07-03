## Greetings developers of the "interwebs", welcome to anime-next's wiki

#### anime-next : methods :package:

##### anime.remove(target)

Remove one or multiple targets from the animation.

```javascript
anime.remove('.item-2'); // Will remove all divs with the class '.item-2'
```

##### anime.getValue(target, property)

Get current valid value from an element.

```javascript
anime.getValue('div', 'translateX'); // Will return '100px'
```

##### anime.random(x,y)

Generate a random number between two numbers.

```javascript
anime.random(10, 40); // Will return a random number between 10 and 40
```

##### anime.includes(arr,value)

checks whether a string, array or arraylike object contains
a certain value

```javascript
anime.includes([1,2,3,4], 4); // -> true returns true there is indeed a 4 in the array
```

##### anime.flattenArr(array)

flattens arrays

```javascript
anime.flattenArr([1,2,[3,4,[5]]]); // -> [1,2,3,4,5]
```

##### anime.dropArrDupes(array)

removes dulicate values from arrays

```javascript
anime.dropArrDupes([1,2,3,3,3,3,4,5]); // -> [1,2,3,4,5]
```

##### anime.cloneObj(obj)

clones objects

```javascript
  anime.cloneObj({ a : 1 , b : { c : 2}}); // -> { a : 1 , b : { c : 2}}
```

##### anime.mergeObjs(array)

merges objects, similar to Object.assign

```javascript
  anime.mergeObjs({ a : 1 } , { b : { c : 2}}); // -> { a : 1 , b : { c : 2}}
```

### anime-next : properties :memo: 

##### anime.list

Return an array of all active animations objects

```javascript
anime.list;
```

##### anime.speed = x

Change all animations speed (from 0 to 1).

```javascript
anime.speed = .5; // Will slow down all animations by half of their original speed
```

##### anime.easings

Return the complete list of anime's easing functions

```javascript
anime.easings;
```

