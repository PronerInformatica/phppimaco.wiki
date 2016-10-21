Classe P é a classe onde conseguimos criar parágrafos dentro das Etiquetas

## __construct()
Ao instanciar o objeto P você pode passar como parâmetro uma string para criar uma paragrafo rapidamente.
### parâmetros
* Conteúdo (string)(opcional)

### retorno
* NULL
```php
<?php
use Proner\PhpPimaco\Tags\P;

$p = new P('texto');
```

## setSize()
Este método defini tamanho da fonte do parágrafos em milímetros.
### parâmetros
* tamanho da fonte a ser definido (int)

### retorno
* Objeto Proner\PhpPimaco\Tag
```php
<?php
$p = new P('texto');
$p->setSize(4);
```

## b()
Este método aplica o estilo negrito ao parágrafo.
### parâmetros
* NULL

### retorno
* Objeto Proner\PhpPimaco\Tags\P
```php
<?php
use Proner\PhpPimaco\Tags\P;

$p = new P('texto');
$p->b();
```

## br()
Este método adiciona uma quebra de linha ao parágrafo.
### parâmetros
* NULL

### retorno
* Objeto Proner\PhpPimaco\Tags\P
```php
<?php
use Proner\PhpPimaco\Tags\P;

$p = new P('texto');
$p->br();
```

## render()
Este método retorna o HTML do parágrafo pronto. Observação: Este método é disparado pela Classe Tag, então precisa se preocupar com esse método.
### parâmetros
* NULL

### retorno
* O HTML da (String)
```php
<?php
use Proner\PhpPimaco\Tags\P;

$p = new P('texto');
$html = $p->render();

echo $html;
/*Tela
<span>texto</span>
*/
```