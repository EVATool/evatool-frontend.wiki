---
type: decision
acronym: sig-api-style
title: >
    Use SASS for style configuration  
decision_type: must
belongs_to: apis
status: _1_open
responsible: JLÜ;JSP
deadline: 2021-03-22
todos:
    
history:
    v1:
        date: 2021-03-22
        comment: created initially
---

## Why is there need for such a decision?

In order to reach a global style configuration all teams must use the same stylesheet language.

## Additional sources for better understanding the background

[SASS](https://sass-lang.com/)

[LESS](http://lesscss.org/)

[Sass(scss) vs Less](https://lightweb-media.de/tech/sass-vs-less/)

[Sass vs. Less](https://www.educba.com/sass-vs-less/) 

## Viable Options

* LESS
* Sass(Scss)

## Alternatives not seriously considered

* plain CSS

## How is this decision evaluated?

The linked sources have been reviewed and the syntax was compared with plain css which are used at this time in the project.

## Resolution Details

The pair has decided that the best option will be SASS with using SCSS Syntax.

Both preprocessors are popular among web designers. SASS users can easily choose their syntaxes, and the developer can decide when to move away from CSS rules. On the other hand, LESS has an advantage in functions where users can activate mixins when certain conditions occur. SASS also provides loops and cases which programmers know. Hence it is totally dependent upon the developers and the project requirement which language they prefer. Both these languages have their advantages and disadvantages. Finally, the one selected provides the best features that are developed in them.

## Reasons for the resolution

The comparison between the syntax SASS,SCSS and LESS showed that SCSS is similar to CSS syntax.