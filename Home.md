# Detected bugs

## Splitter

- [X] ~~[es] Úsalo~~ [[fixed in commit b38f047]](https://github.com/citiususc/Linguakit/commit/b38f047b7be50ec1acb99ad7fce4ff8e7d4b3138)  
    Some verbal forms are not splitted correctly when they start with uppercase.   
    > _Úsalo con precaución._  
  
    **expected**: 'Usa', 'lo', 'con', 'precaución', '.'    
    **got**: 'Úsalo', 'con', 'precaución', '.'   

    With two clitics as well [[fixed in commit 2e28d5d]](https://github.com/citiususc/Linguakit/commit/2e28d5daadf7cdfb9afd5516d7da9be16c120547)
    > _Ábreselo antes._

    **expected**: 'Abre', 'se', 'lo', 'antes', '.'    
    **got**: 'Ábreselo', 'antes', '.'

- [X] ~~[gl] Este~~   [[fixed in commit e09dd4f]](https://github.com/citiususc/Linguakit/commit/e09dd4f50864ebd2841fb400c624dcba425a91cb)  
    The determiner _este_ is incorrectly splitted at the beginning of the sentence.  
    > _**Este** xeito._  

    **expected**: 'Este', 'xeito', '.'  
    **got**: 'Es', 'te', 'xeito', '.'

    Value of variable $excep

- [ ] [es] Abráselo   
    Some imperative forms of _abrasar_ are incorrectly lemmatized as _abrir_ when combined with some clitics.  
    > _**Abráselo** inmediatamente._  

    **expected**: 'Abrase', 'lo'  
    **got**: 'Abra', 'se', 'lo'   

- [X] ~~[es] Enseñarlo~~   [[fixed in commit 27c9f8e]](https://github.com/citiususc/Linguakit/commit/27c9f8e678dfd8a06c357b1b7cb3a89b53c62343)     
    Verb forms having non-ascii chars (ex. "ñ") and clitics attached are incorrectly splitted. 
    > _Quiero **enseñarlo**._  

    **expected**: 'enseñar', 'lo'  
    **got**: 'enseñarlo'   

- [X] ~~[gl] Splitted entities~~    [[fixed in commit 706a7bd]](https://github.com/citiususc/Linguakit/commit/706a7bd7155c748981c42dd7ce341d8d55af410f)  
    Some entities are splitted even in non ambiguous positions (middle of the sentence).  
    > _O concerto foi na **Casa das Crechas**_  

    **expected**: 'Casa', 'de', 'as', 'Crechas'  
    **got**: 'Casa', 'de', 'as', 'Cre', 'che', 'as'  

    Other examples: Follas Vellas, Ponte Caldelas, Alfama, Área Central, Rías Baixas, Torrente Ballester, Apóstolo, Orella 

- [X] ~~[es] Correos~~ [[fixed in commit 7a53f3a]](https://github.com/citiususc/Linguakit/commit/7a53f3aafd80a235fd7d3df93dfef87cd1d0a9b0)   
    The entity _Correos_ is ambiguous with the imperative form _correos_ (_corred_ + _os_)
    > _Tengo que ir a **Correos** inmediatamente._  

    **expected**: 'Correos'  
    **got**: 'Corred', 'os'   

- [X] ~~[es] Reírse~~ [[fixed in commit 23fab4a]](https://github.com/citiususc/Linguakit/commit/23fab4a3ef42972205b902bb5cae54fa9e276f87)   
    Verbs with accented infinitives are incorrectly splitted when combined with one clitic.
    > No quiere _**reírse** de él._  

    **expected**: 'reír', 'se'  
    **got**: 'reírse'   

## Tagger

- [X] ~~[gl] a ría~~ [[fixed in commit ac8d345]](https://github.com/citiususc/Linguakit/commit/ac8d3459f3923e8baf9cfbd4505d0ade5663bac0)    
    > _A **ría** de Vigo._   

    **expected**: "ría ría NCFS000"   
    **got**: "ría rir VMII3S0"    

- [ ] [pt] Mos   
    This entity is incorrectly splitted and tagged as PP+PP, even at positions without ambiguity (e.g. starting with an uppercase letter and in the middle of the sentence).
    > (pt) _Estive em **Mos** no verão._  

    **expected**: "Mos mos NP00000"   
    **got**: "Mos me+os PP+PP"    

## NER/NEC

- [X] ~~[es] Castilla-La Mancha~~ [[fixed in commit cb6508c]](https://github.com/citiususc/Linguakit/commit/cb6508c381cd25ca2b4049606a0c7472b3521f98)    
    This is a multi-token entity, but is treated as two independent entities.
    > _Yo soy de Castilla-La Mancha._   

    **expected**: "Castilla-La_Mancha NP00G00"   
    **got**: "Castilla-La castilla-la NP00V00   
             Mancha mancha NP00G00"    
