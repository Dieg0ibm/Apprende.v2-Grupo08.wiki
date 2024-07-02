![](https://cdn.discordapp.com/attachments/1235427666975526966/1257531301578145883/image.png?ex=6684beca&is=66836d4a&hm=acab396ef6f72a72acee9ab337e5abd5d62ae25e407104562da0cf4c129c8531&)

Estos son dos issues que sonar cloud reviso, todos los issues que se tienen impacto en la
mantenibilidad. La única observación que sonarcloud realizo son los duplicados de strings
literales, si no lo fijamos como una constante tendremos que modificar todas las lineas de
codigo que tengan en el string en caso de querer realizar un ajuste.

Abordaremos todas las recomendaciones dadas por la aplicación, crear codigo que sea facil
de mantener o de tratar es importante para un trabajo eficiente, definiremos constantes para
strings que se repitan a lo largo del codigo.

Aprobamos el quality gate.

"_A Quality Gate is a set of measure-based, Boolean conditions. It helps you know_
_immediately whether your projects are production-ready. Ideally, all projects will use the_
_same quality gate. Each project's Quality Gate status is displayed prominently on its_
_homepage._"

[sonarcloud.pdf](https://github.com/user-attachments/files/16061053/sonarcloud.pdf)
