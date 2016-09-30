Classe Tag a classe onde vamos criar as nossas etiquetas(tag) e vai ser ela que adicionamos na classe principal Pimaco

## __construct
Ao instanciar o objeto Tag você pode passar como parâmetro uma string para criar uma tag rapidamente, mas esse parâmetro é opcional
### parâmetros
* Conteúdo (string)(ppcional)
```php
<?php
$tag = new Tag();

$tag = new Tag('primeira tag'); // Parâmetro opcional
?>
```

## loadConfig
Este método é responsável por carregar as definições da etiqueta presentes no template. Observação: Este método é disparado pela Classe Pimaco, então precisa se preocupar com esse método.
### parâmetros
* Arquivo do template (string)
* Caminho absoluto a onde se encontra o arquivo de template (string)
```php
<?php
$template = "6182.json";
$path = dirname(__DIR__) . "/templates/";

$tag = new Tag();
$tag->loadConfig($template,$path);
?>
```

## setSize
Este método defini tamanho da fonte da etiqueta em milímetros.
### parâmetros
* tamanho da fonte a ser definido (int)
```php
<?php
$tag = new Tag();
$tag->setSize(4);
?>
```

## setPadding
Este método defini o espaçamento interno da etiqueta em milímetros. Este espaçamento vai ficar para o topo, direita, embaixo e esquerda.
### parâmetros
* tamanho do espaçamento a ser definido (int)
```php
<?php
$tag = new Tag();
$tag->setPadding(4);
?>
```