  work.ge

`$('.data-list .data-row').map((i,d)=>$(d).find('.data-cell').map((i,c)=>$(c)))`


Salary parsing
```javascript
JSON.stringify(  
    data.values.map(d=>{ return  d?
                                 {
                                    s:d.match(/[\d,\, ]+/g)
                                      .map(m=>m.trim())
                                      .map(m=>m.replace(/[\,,\s]/g, ""))
                                      .filter(m=>m)
                                      .map(p=>parseInt(p)),
                                    t:d}
                                  :null}),
null,'  ')
```
