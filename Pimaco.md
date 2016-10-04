Classe Pimaco é a classe principal onde vamos colocar todas as nossas etiquetas(tag) e responsavel por carregar todas informações dos templates.

##Entancando o objeto Pimaco
Ao estanciar o objeto Pimaco você precisa passar o template a ser utilizado, todos os templates estão na pasta template e podem ser identificados pelos códigos da própria Pimaco.
```php
<?php
$pimaco = new Pimaco('6182');
?>
```

##Carregando templates de outro lugar
Você pode ter seus próprios templates e apontar para classe o caminho como no exemplo abaixo
```php
<?php
$pimaco = new Pimaco('6182','caminho_do_template');
?>
```

## Métodos
###addTag()
addTag – a responsavel por adicionar um objeto Tag para dentro da Pimaco
```php
<?php
$tag = new Tag('tag');
$pimaco = new Pimaco('6182');
$pimaco->addTag($tag)
?>
```
###getTags()
getTags – Retorna no formado de array dos as tags adicionadas atualmente
```php
<?php

$tag = new Tag('tag');
$pimaco = new Pimaco('6182');
$pimaco->addTag($tag);
$tags = $pimaco->getTags();
print_r($tags);

/*
array:1 [
  0 => "<div style='float: left;width: 101.6mm;height: 33.9mm;border: 0.1mm solid black;'><span style='margin: 0mm;padding: 0mm;'>tag</span></div>"
]
*/
?>
```

###jump()
jump – Adiciona etiquetas vazias
```php
<?php

$tag = new Tag('tag');
$pimaco = new Pimaco('6182');
$pimaco->jump(2)
$pimaco->addTag($tag);
$pimaco->output();
?>
```

###render()
render – Este método é responsável por montar e retornar o HTML de toda página
```php
<?php
$tag = new Tag('tag');
$pimaco = new Pimaco('6182');
$pimaco->addTag($tag)
$html = $pimaco->render();

/*
<div style='float: left;width: 101.6mm;height: 33.9mm;border: 0.1mm solid black;'><span style='margin: 0mm;padding: 0mm;'>tag</span></div><div style='float: right;width: 101.6mm;height: 33.9mm;border: 0.1mm solid black;'><span style='margin: 0mm;padding: 0mm;'></span></div>
*/
?>
```

###output()
output - Aqui retorna já em tela o seu PDF pronto
```php
<?php
$tag = new Tag('tag');
$pimaco = new Pimaco('6182');
$pimaco->addTag($tag)
$pimaco->output();
?>
```