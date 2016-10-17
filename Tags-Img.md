Classe Img é a classe onde conseguimos colocar imagens dentro das Etiquetas

## Formado de imagens testadas
* JPEG
* PNG
* GIF

## __construct()
Ao instanciar o objeto Img você pode passar como parâmetro uma string para criar uma paragrafo rapidamente.
### parâmetros
* Conteúdo (string)
* Type Code (string)(Opcional)

### retorno
* NULL
```php
<?php
use Proner\PhpPimaco\Tags\Img;

$img= new Img('teste.png');
```

## setWidth()
Este método defini a largura da Imagem
### parâmetros
* largura (int)

### retorno
* Objeto Proner\PhpPimaco\Tags\Img
```php
<?php
use Proner\PhpPimaco\Tags\Img;

$img = new Img('teste.png');
$img->setWidth(4);
```

## setHeight()
Este método defini a altura do Imagem
### parâmetros
* altura (int)

### retorno
* Objeto Proner\PhpPimaco\Tags\Img
```php
<?php
use Proner\PhpPimaco\Tags\Img;

$img = new Img('123456789');
$img->setHeight(4);
```

## setMargin()
Este método adiciona margem a Imagem. Você pode colocar a margem como um inteiro para colocar margem nos quatro lados ou passar um array com inteiros para definir as margem em cada lado separadamente.
### parâmetros
* margin (int) ou margin (array)

### retorno
* Objeto Proner\PhpPimaco\Tags\Img
```php
<?php
use Proner\PhpPimaco\Tags\Img;

$img = new Img('123456789');
$img->setMargin(4);
$img->setMargin([2,4,2,4]); // Em cima, Direita, Em baixo, Esquerda
```

## setAlign()
Este método define o alinhamento da imagem.
### parâmetros
* align (string)

### retorno
* Objeto Proner\PhpPimaco\Tags\Img
```php
<?php
use Proner\PhpPimaco\Tags\Img;

$img= new Barcode('123456789');
$img->setAlign('left');
``