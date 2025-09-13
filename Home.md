# Log

Log de experimento sobre los píxeles en modo texto, usando los caracteres unicode de Braile

# 2025-09-13

A través de redes sociales me enteré de este pull-request que se hizo al kernel de linux: https://github.com/torvalds/linux/pull/1290

Echando un vistazo a los ficheros, vi estos asombrosos dibujos ASCII... en modo texto!!

```
  ⠀⠀⠀ ⠀⠀⠀⠀⢠⠴⠫⠩⠳⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
 ⠀⠀⠀⠀⠀⠀⣠⠖⠏⠅⠅⠅⠅⠅⠝⢦⡀⠀⠀⠀⠀⠀⠀⠀⠀
 ⠀⠀⠀⢀⡴⠏⠅⠅⠅⠅⠅⠅⠅⠅⠅⠅⠝⢦⡀⠀⠀⠀⠀⠀⠀
 ⠀⠀⣸⠩⠨⠨⠨⠨⠨⠨⠨⠨⠨⠨⠨⠨⠨⠨⠳⡄⠀⠀⠀⠀
 ⠀⢀⡯⠨⠨⠨⠈⡈⠨⡈⡈⡈⣈⡈⠈⡈⡈⡈⡈⡇⠀⠀⠀⠀
 ⠀⢸⡨⡪⡪⠊⠴⠿⡌⠪⡨⡂⣿⡿⠖⠈⠪⡪⡨⡻⣦⡀⠀⠀⠀
 ⣠⡯⡪⡊⡰⠿⠹⠿⢿⣦⣈⣂⣿⡿⠿⠿⠷⠈⡪⡪⡨⣳⠀⠀⠀
 ⡯⡪⡨⡂⢰⡇⠘⠃⢰⡟⣿⣿⢳⡆⠘⠃⢸⡆⠨⡪⡪⣺⠀⠀⠀
 ⣯⡪⡪⡂⣜⠧⠀⠀⠜⣡⣶⣶⡘⠧⠀⠀⠴⠃⢐⢕⢅⢵⠃⠀⠀
 ⠘⢮⡨⡢⠈⡻⣧⣻⣿⣯⣙⣋⣽⣿⣿⡏⠠⠪⡨⣪⡾⠁⠀⠀⠀
 ⠀⠀⠉⠉⡯⡪⡂⠈⡙⡛⠛⠛⠛⡛⡋⡀⠨⡪⣺⠁⠀⠀⠀⠀⠀
 ⠀⣀⣀⣠⡯⡈⠀⣊⡪⠈⠒⠗⠊⢈⣈⣂⠈⡊⡯⠤⣄⠀⠀⠀⠀
 ⢸⣱⣿⣷⡌⢰⣿⣿⣿⣄⠀⠀⢰⣿⣿⣿⣧⢊⣾⣿⣿⠀⠀⠀⠀
 ⠸⣝⣿⣟⣃⢸⣿⣿⣿⣿⠀⠀⣿⣿⣿⣿⣿⣨⠿⠿⠟⠀⠀⠀⠀
 ⠀⠀⠀⠀⠀⠹⢿⣿⣿⡿⠓⠒⠒⠿⣿⣿⡿⠋⠀⠀⠀⠀⠀⠀


  ⠸⢾⣿⣿⣿⣧⠰⡆⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⢮⢃⣾⣿⣿⠀⠀
  ⠀⠀⣺⣿⣿⣿⠄⢃⡀⠀⠀⠀⢀⣀⡀⠀⠀⢀⠀⠠⠀⡀⠸⢃⣾⣿⠋⠉⠀⠀
  ⡀⢉⠿⠛⠉⣰⣼⣶⠍⡠⡾⢠⣷⣿⣿⣥⠀⠸⣖⡈⣦⣍⠲⣌⠻⢿⣷⢢⢀⣀
  ⣴⠀⢂⣤⣿⣿⠿⠁⡐⠞⠃⠨⣿⣽⣿⣻⡇⣾⡿⢇⠘⢽⣷⡈⢚⡆⠉⡚⣸⣿
  ⡋⠠⡀⠻⠟⠫⠁⠠⠜⠁⠂⠘⠱⢿⣿⣿⡇⢹⡟⠝⠘⠂⠙⠍⠀⠡⠀⠀⠻⠿
  ⢁⢟⣧⡀⠀⠂⢀⣠⣶⣶⣧⠰⣿⣿⣿⣿⡇⣸⣿⣷⢰⣷⣶⣦⡀⠀⢡⡶⠀⠿
  ⢬⣾⣿⣷⡎⣰⣿⣿⣿⣿⣿⣆⢳⣼⣿⣿⡇⢻⣿⠇⣼⣿⣿⣿⣿⣦⡀⠮⢁⠰
  ⣿⣿⣿⣿⠁⣿⣿⡿⠟⠛⠛⠿⣦⠹⣿⣿⢡⡘⢋⣴⡿⠿⠛⠻⠿⣿⡇⠘⡭⡀
  ⣟⣽⣿⣿⠸⠛⢁⣤⠠⠄⠀⠀⢨⣿⣦⣥⣾⣿⣿⣥⡄⠠⠀⠀⠀⣈⢑⠀⣿⠃
  ⢿⣿⣿⣿⢸⣦⣹⣿⣆⠰⠾⣦⣿⣿⣿⣿⣿⣿⣿⣿⣿⣄⠰⠿⣳⣧⣿⠀⢸⣶
  ⠊⢿⣿⣿⢸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡄⢸⣿
  ⠐⠘⣿⣿⡈⣿⣿⣿⣿⣏⣛⠿⣿⣿⣿⣿⣿⣿⣿⣿⡿⢿⣋⣽⣿⣿⣿⠁⢸⡾
  ⠀⠀⠙⣿⣇⢹⣿⣿⣿⣿⣿⣿⣿⣶⣾⣿⣿⣶⣶⣿⣿⣿⣿⣿⣿⣿⠏⠀⣎⡟
  ⣀⠠⣲⠀⠙⠂⠻⢿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡿⠟⠋⠁⠀⠠⠊⠀
  ⣿⡇⣿⠀⠀⠀⠀⠀⠀⠈⠉⠉⢉⡹⣿⣿⡟⣉⠉⠉⠀⠀⠀⠀⠀⠀⠀⠀⢰⣥

  ⢀⢨⢪⢪⢪⠪⠪⠊⠌⡐⢐⢀⠂⠔⡀⡂⢂⠂⡂⡐⡐⠠⠁⠅⠣⠱⡑⡕⢔⢄
  ⢕⢕⠅⠇⠊⠄⠡⠨⠐⡐⢐⠐⣈⢄⠂⠀⠂⢐⣐⠐⠠⠡⠁⠅⠌⡐⡈⠌⠢⡣
  ⠕⠡⠈⠄⠅⠌⠨⠠⢁⢂⠂⢄⡾⣇⢠⣿⣳⡄⣟⣧⠈⠄⠅⠅⡁⡂⠔⡈⡐⠠
  ⠨⠠⠡⠡⠨⠈⠄⠅⡂⢂⠂⢺⢯⣏⠘⠗⠟⢈⣷⡻⠆⠡⢈⠂⡂⢂⠡⢐⠠⢁
  ⡠⠡⠨⠠⠡⠨⠈⠔⠠⠡⠨⠀⠻⠽⠳⠖⠖⣟⠾⠝⠀⡁⠂⡂⢂⢁⠂⡂⠌⠄
  ⡪⡢⡡⠈⠄⢁⠈⡀⠂⡀⠂⡈⠀⠄⠂⡀⠂⡀⠠⠀⠂⡀⠂⠠⠀⠄⠂⡀⠅⢬
  ⡪⣊⠆⠐⡀⡢⡐⡐⢔⢐⠅⡢⠁⠄⡁⠄⠂⡐⢀⠁⡂⠐⢈⠠⠁⠄⠁⠄⠠⢸
  ⡪⡪⢂⣐⣀⠂⠊⡈⠢⠑⠌⠢⠂⢁⠀⢂⠁⠄⠂⠐⠠⢈⠠⠐⠀⠅⠨⢀⠡⡴
  ⡪⢊⢼⣫⢾⣸⢣⢲⢲⢱⠈⡢⠪⠠⠨⠠⡐⠠⠡⡈⠢⢐⠐⡜⢈⠨⠂⠢⡀⢝
  ⢊⢰⢿⢸⠇⡏⣮⢿⣽⡡⡁⡆⠡⠡⢑⠠⠂⠡⢑⠐⠡⢁⠂⡑⠅⡂⡂⠡⡂⢨
  ⠌⣞⡯⠸⡁⡂⣽⣛⡾⠯⡢⠸⣪⠨⠠⡈⠌⠪⡀⠌⢌⠐⠄⠨⡂⢠⠨⠂⢶⠐
  ⢇⢇⠣⢁⠂⠄⠷⠻⠻⠻⡯⣧⣝⢽⣪⡶⣵⡥⡿⠼⠢⠱⠥⠨⡐⡜⠖⡩⠀⢨
  ⠕⡕⡨⠐⠨⢀⢱⣽⢍⠔⣮⡳⣟⣿⢯⡿⣯⢯⠔⠜⣽⣽⣖⠐⠄⡂⢇⠂⠅⡰
  ⢗⠌⠄⠅⡨⠐⢬⡻⣾⣼⣾⣿⣟⣿⣻⣟⣿⣧⣷⣳⣿⣿⡯⡈⡂⠆⡑⠨⢈⢎
  ⢡⢃⠨⠐⠠⠈⠄⠯⣷⣻⡾⣷⡿⣯⣿⢿⣽⣾⢯⣟⣾⣳⡏⠢⢐⢀⢂⢰⢑⠕
  ⢑⠡⡂⢍⠪⢢⡥⣦⢝⡷⣟⣿⣻⣿⣽⣿⣻⣾⣿⣽⡾⣷⠣⣑⠵⠊⠔⡡⠡⡑
  ⢂⡣⡊⢆⢃⢐⠅⠙⢿⡿⣿⣻⣯⣗⣖⣽⣽⣷⡿⣷⡿⢋⠂⠔⠀⠅⡂⠪⠨⡂
  ⢑⢌⠌⢆⢑⢅⡊⠄⠂⢉⠛⠿⣽⢿⣯⡿⣷⢟⠫⠁⠂⡐⢈⠠⡈⡐⠠⠈⢌⠢
  ⡑⡔⡱⢑⢑⠔⡄⠇⡅⡡⡀⡂⢆⢫⢫⢩⡢⡕⡅⢈⢐⠀⢐⠀⠂⠄⠅⡊⠠⣁
```

En el pull-request hay muchos más. Examinándolos con más detalle vi que estaban hecho a partir de los bloques de braile del código unicode:  https://www.compart.com/en/unicode/block/U+2800

Esto me ha dado la idea de hacer una pantalla en modo texto, con esos píxeles. Y poder así dibujar líneas y hacer animaciones en modo texto pero con más resolución. Ofrece todo un mundo de posibilidades

El objetivo de este proyecto, y de este log, es estudiar estos bloques y hacer experimentos para implementar una pantalla gráfica con estos píxeles, pero en modo texto



