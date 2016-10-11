# Some notes

## Comparison of Python and JavaScript
[split](./python-vs-js-on-split)
[return a sorted string](./return-a-sorted-string)

~| Python | JavaScript
------------ | ------------ | -------------
string sort| ```''.join(sorted('bca')) # 'abc'``` | ```'bca'.split('').sort().join(''); //'abc'```
sort array ```a = [[3,4],[1,5]]``` |  ``` a.sort(key=lambda x: x[0])```  |  ```a.sort(function(i,j){return i[0]-j[0]})```
split      |  ```'hello world'.split() # ['hello','word'] same as split(' ') ''.split() # [] ''.split(' ') # [''] ```|  ```'hello world'.split();// 'hello, world' 'hello world'.split(' ');//['hello', 'world'] ''.split(); //[''] ''.split('');//[]```


~| Python | Java
------------ | ------------ | -------------
string replace| ```a='123,abc'; b=re.sub(r'[^a-zA-Z]','',a) #'abc'``` | ```String b= a.replaceAll('[^a-zA-Z]',''); //'abc'```