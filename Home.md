[Welcome to the brailleblaster wiki!
](https://github.com/barionleg/brailleblaster/wiki/Home)

# [Releases](https://github.com/barionleg/brailleblaster/releases/)


[<img width="204" height="146" alt="image" src="https://github.com/user-attachments/assets/1604c7f3-361b-4de4-9b25-4b6bcb49e487" />
](https://nimac.us/accessible-media-producers/)
### [About accessible-media-producers](https://nimac.us/accessible-media-producers/)




[Улучшения в математике](https://github.com/barionleg/dbRAIllE_Y_AW/wiki/braille-chrome-extension#:~:text=d%27wordginal%20Pyccku%C3%BC%20sounds%3A-,%D0%A3%D0%BB%D1%83%D1%87%D1%88%D0%B5%D0%BD%D0%B8%D1%8F%20%D0%B2%20%D0%BC%D0%B0%D1%82%D0%B5%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B5,-%D0%A2%D0%B5%D0%BF%D0%B5%D1%80%D1%8C%20%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE%20%D0%B2%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D1%8F%D1%82%D1%8C)

Теперь можно вставлять математические уравнения с других сайтов и источников. Не нужно выделять уравнение и нажимать на Math Translation Toggle. Теперь используйте Ctrl+Shift+M, чтобы вставить Math из другого источника. Индикаторы изменения кода Nemeth работают, когда настройки перевода установлены соответствующим образом и когда используется переключатель математического перевода. Исправлена ​​ошибка, возникавшая при вводе строки текста в первой строке документа и последующем вводе на второй строке с помощью ASCII Math Hub: первая строка текста оставалась на первой строке, а во второй строке вставлялась математическая формула ASCII. В соответствии с рекомендациями UEB по техническим материалам пустая строка работает в редакторе пространственных математических данных для матриц [UEB](https://en.wikipedia.org/wiki/Unified_English_Braille).



[BrailleBlaster-tutoreal-on-d'wordginal-Physic-Chemie-Pycckuuü](https://github.com/barionleg/brailleblaster/wiki/BrailleBlaster-tutoreal-on-d'wordginal-Physic-Chemie-Pyccku%C3%BC)

L:/Clones_github/braille_ok/morse-gh-pages/manualV2_1.html


https://github.com/barionleg/brailleblaster/releases/tag/continuous



https://www.brailleblaster.org/download.php


# BrailleBlaster

BrailleBlaster is a free, open-source Braille transcription program developed by the American Printing House for the Blind (APH). It assists individuals and professional transcribers in producing high-quality Braille materials, ensuring that individuals who are blind have timely access to essential reading resources.

## Obtaining BrailleBlaster

At the moment no production ready release has been made of the open-source BrailleBlaster. This section will be updated with details of a production release when it is made. In the meantime users who want such a release should consider using the [previous proprietary version of BrailleBlaster](https://brailleblaster.org/download.php).

Users who want to be on the bleeding edge and are prepared to take the risks of using development builds may wish to try out the [continuous release](https://github.com/aphtech/brailleblaster/releases/continuous). See the below details for running a development build.

## Building BrailleBlaster

BrailleBlaster uses the maven build system and requires a Java Development Kit of Java21 or higher to be installed. You do not need to have maven installed as BrailleBlaster includes some maven wrapper scripts which will be able to download the required version of maven. To build BrailleBlaster run the following command at the root of the source tree:
```command line
mvnw package
```
Once the build finishes you will find the application in brailleblaster-app/target/dist.

## Running a development build

To run a development build of BrailleBlaster, either one you built yourself or from the continuous release, you will need Java21 or higher installed. On Windows or Linux issue the following command from the root of your build:
```command line
java -jar brailleblaster.jar
```
Mac users will need a different command which is:
```bash
java -XstartOnFirstThread -jar brailleblaster.jar
```
