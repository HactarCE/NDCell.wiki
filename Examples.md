# Examples

## Conway's Game of Life

```
@ndca 0

@name "Conway's Game of Life"
@author "HactarCE"
@designer "John Conway"
@year "1970"
@url "https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life"

@pattern r"bo$2bo$3o!"

@transition {
  set total = napkin.outer.count(#live)
  if total == 3 {
    become #live
  } else if total == 2 {
    remain
  } else {
    become #dead
  }
}
```

## Wireworld

```
@ndca 0

@name "Wireworld"
@author "HactarCE"
@designer "Brian Silverman"
@year "1987"
@url "https://en.wikipedia.org/wiki/Wireworld"

@pattern r".BA$C2.4C$.2C!"

@states [ _, #head, #tail, #wire ]

@transition {
  if this is #head {
    become #tail
  }
  if this is #tail {
    become #wire
  }
  if this is #wire and napkin.outer.count(#head) is 1..2 {
    become #head
  }
}
```

## HPP

```
@ndca 0

@name "HPP"
@author "HactarCE"
@designer "Hardy, Pomeau, and de Pazzis"
@year 1973
@url "https://en.wikipedia.org/wiki/HPP_model"

// States are defined to remain compatible with Golly's HPP implementation.
@states [
  [#space, #wall] #w:[0, 1] #n:[0, 1] #e:[0, 1] #s:[0, 1],
  #sink,
  #source #w #n #e #s,
]

@transition {
  set westbound = napkin[E] is #w
  set northbound = napkin[S] is #n
  set eastbound = napkin[W] is #e
  set southbound = napkin[N] is #s
  if this is #space {
    set total = westbound + northbound + eastbound + southbound
    if total == 2 {
      if northbound {
        become #e & #w
      } else {
        become #n & #s
      }
    } else {
      become #w:(westbound) & #n:(northbound) & #e:(eastbound) & #s:(southbound)
    }
  }
  if this is #wall {
    become #w:(eastbound) & #n:(southbound) & #e:(westbound) & #s:(northbound)
  }
}
```
