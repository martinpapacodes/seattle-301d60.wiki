According to Wikipedia, functional programming is ," a style of building structure and elements of computer programs that treats computation as the evaluation of mathematical functions and avoids changing state and mutable data.

* Functional programming was inspired by Lambda Calculus.

There are three times of programming, imperative , object-oriented, and functional. 

#Below is example of imperative:
```
const arr = [1, 2, 3, 4, 5, 6 ,7 ,8 ,9]

function getOdds(arr){
   let odds = [ ];
    for(let i = 0; i < arr.length + 1; i++){
          if ( i % 2 !== 0 ){
             odds.push( i )
          };
        };
    return odds
  };
console.log(getOdds(arr))
// logs [1, 3, 5, 7, 9]
```

#Below is example of functional:
```
function getOdds2(arr){
   return arr.filter(num => num % 2 !== 0)
}
console.log(getOdds2(arr))
// logs [ 1, 3, 5, 7, 9 ]
// this can be even shorter
const getOdds3 = arr => arr.filter(num => num % 2 !== 0)
console.log(getOdds3(arr))
// logs [ 1, 3, 5, 7, 9 ]
```

As you can see the difference between is that functional is more cleaner and more readable. With imperative, we are defining every event that happens in this case filtering an array.

With functional, we describe the outcome that we want to see by using the filter method of an array. 

Reference: 
https://codeburst.io/a-beginner-friendly-intro-to-functional-programming-4f69aa109569

