SonarCloud encontró los 2 siguientes issues dentro de nuestro sistema:

![](https://cdn.discordapp.com/attachments/1235427666975526966/1257531301578145883/image.png?ex=6684beca&is=66836d4a&hm=acab396ef6f72a72acee9ab337e5abd5d62ae25e407104562da0cf4c129c8531&)

La única observación que sonarcloud realizó son los duplicados de strings iguales, donde si quisieramos cambiar el nombre de ese apartado tendriamos que modificar todas las líneas de código que tengan en el string, es por este motivo que para corregir el issue se definió una constante al comienzo del código de stm.py y en clases.py, para así solucionar este issue.

## Recomendaciones hechas por SonarCloud
Consideramos que nuestra API aborda todas las recomendaciones dadas por la aplicación tales como, crear código fácil de mantener o de tratar. Algo sumamente importante para trabajar de manera eficiente y evitar problemas. Consideramos esto ya que nuestro sistema no presentó múltiples issues que aborden distintas problemas. Solo presentó las mencionadas anteriormente.

## Quality gate aprobados
Aprobamos el siguiente quality gate:

"_A Quality Gate is a set of measure-based, Boolean conditions. It helps you know_
_immediately whether your projects are production-ready. Ideally, all projects will use the_
_same quality gate. Each project's Quality Gate status is displayed prominently on its_
_homepage._"

