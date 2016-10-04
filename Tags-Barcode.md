Classe P é a classe onde conseguimos criar barcode dentro das Etiquetas

## __construct()
Ao instanciar o objeto Barcode você pode passar como parâmetro uma string para criar uma paragrafo rapidamente.
### parâmetros
* Conteúdo (string)
* Type Code (string)(Opcional)

### retorno
* NULL
```php
<?php
use Proner\PhpPimaco\Tags\Barcode;

$barcode = new Barcode('123456789');
```

## setWidth()
Este método defini a largura do Barcode
### parâmetros
* largura (int)

### retorno
* Objeto Proner\PhpPimaco\Tags\Barcode
```php
<?php
use Proner\PhpPimaco\Tags\Barcode;

$barcode = new Barcode('123456789');
$barcode->setWidth(4);
```

## setHeight()
Este método defini a altura do Barcode
### parâmetros
* altura (int)

### retorno
* Objeto Proner\PhpPimaco\Tags\Barcode
```php
<?php
use Proner\PhpPimaco\Tags\Barcode;

$barcode = new Barcode('123456789');
$barcode->setHeight(4);
```

## setMargin()
Este método adiciona margem ao Barcode. Você pode colocar a margem como um inteiro para colocar margem nos quatro lados ou passar um array com inteiros para definir as margem em cada lado separadamente.
### parâmetros
* margin (int) ou margin (array)

### retorno
* Objeto Proner\PhpPimaco\Tags\Barcode
```php
<?php
use Proner\PhpPimaco\Tags\Barcode;

$barcode = new Barcode('123456789');
$barcode->setMargin(4);
$barcode->setMargin([2,4,2,4]); // Em cima, Direita, Em baixo, Esquerda
```

## setAlign()
Este método define o alinhamento do barcode.
### parâmetros
* align (string)

### retorno
* Objeto Proner\PhpPimaco\Tags\Barcode
```php
<?php
use Proner\PhpPimaco\Tags\Barcode;

$barcode = new Barcode('123456789');
$barcode->setAlign('left');
```

## render()
Este método retorna o HTML do parágrafo pronto. Observação: Este método é disparado pela Classe Tag, então precisa se preocupar com esse método.
### parâmetros
* NULL

### retorno
* O HTML do (String)
```php
<?php
use Proner\PhpPimaco\Tags\Barcode;

$barcode = new Barcode('123456789');
$html = $barcode->render();

echo $html;
/*Tela
<img style='float: left' src='data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMoAAAAeAQMAAABXBBPSAAAABlBMVEX///8AAABVwtN+AAAAAXRSTlMAQObYZgAAAC1JREFUKJFj+Mx/2Maeh+eDPbPNB57D9ufPH7YxsD/zwd74AMOo1KjUqBRMCgBS6GBUqpqy9wAAAABJRU5ErkJggg=='>
*/
```