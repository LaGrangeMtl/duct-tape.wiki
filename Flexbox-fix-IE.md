Dans IE10 et 11, on peut mettre un min-height sur le parent, mais les enfants ne prendront pas compte du height du parent comme s'il n'avait pas été défini.

Dans IE10, le flex par défaut est 0 0 auto, comparativement aux autres qui sont 0 1 auto.

Dans EI11 (win10) justify-content: space-between, prend en considération les pseudo-elements et les éléments en absolue... donc il faut mettre le div qui est en absolue entre les div qui sont positionnés.