# Linguakit wiki

## Detected bugs

### Splitter

- [X] ~~[es] Úsalo~~ [[fixed in commit b38f047]](https://github.com/citiususc/Linguakit/commit/b38f047b7be50ec1acb99ad7fce4ff8e7d4b3138)  
    Some verbal forms are not splitted correctly when they start with uppercase.   
    > _Úsalo con precaución._  
  
    **expected**: 'Usa', 'lo', 'con', 'precaución', '.'    
    **got**: 'Úsalo', 'con', 'precaución', '.'   

- [ ] [gl] Este   
    The determiner _este_ is incorrectly splitted at the beginning of the sentence.  
    > _Este xeito._  

    **expected**: 'Este', 'xeito', '.'  
    **got**: 'Es', 'te', 'xeito', '.'  

### Tagger

- [X] ~~[gl] a ría~~ [[fixed in commit ac8d345]](https://github.com/citiususc/Linguakit/commit/ac8d3459f3923e8baf9cfbd4505d0ade5663bac0)    
    > _Vin a ría onte._    
