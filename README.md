# 📌 Antisèche PHP Débutant (complet)

Un mémo pratique pour apprendre PHP rapidement.  
Contient : **strings, numbers, arrays, conditions, boucles, PHP+HTML, includes, formulaires (GET & POST)** — avec exemples pour récupérer et afficher les données dans le HTML.

---

## 🔹 Strings (chaînes de caractères)

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `strlen($str)` | Longueur de la chaîne | `strlen("Bonjour") // 7` |
| `strpos($str, "mot")` | Position de la 1ère occurrence | `strpos("Hello World", "World") // 6` |
| `strrev($str)` | Inverser une chaîne | `strrev("Bonjour") // ruojnoB` |
| `substr($str, 0, 5)` | Extraire une partie | `substr("Bonjour", 0, 3) // Bon` |
| `str_replace("a","b",$str)` | Remplacer | `str_replace("jour","soir","Bonjour") // Bonsoir` |
| `strtoupper($str)` | Majuscules | `strtoupper("php") // PHP` |
| `strtolower($str)` | Minuscules | `strtolower("HELLO") // hello` |
| `ucfirst($str)` | Majuscule au début | `ucfirst("bonjour") // Bonjour` |
| `trim($str)` | Supprime espaces autour | `trim("  Salut  ") // "Salut"` |
| `explode(" ",$str)` | String → tableau | `explode(" ", "je code en PHP") // ["je","code","en","PHP"]` |
| `implode("-",$arr)` | Tableau → string | `implode("-",["a","b","c"]) // "a-b-c"` |

---

## 🔹 Numbers (nombres)

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `abs($x)` | Valeur absolue | `abs(-15) // 15` |
| `round($x)` | Arrondi standard | `round(4.6) // 5` |
| `ceil($x)` | Arrondi vers le haut | `ceil(4.2) // 5` |
| `floor($x)` | Arrondi vers le bas | `floor(4.9) // 4` |
| `max($a,$b,…)` | Plus grand nombre | `max(3,7,2) // 7` |
| `min($a,$b,…)` | Plus petit nombre | `min(3,7,2) // 2` |
| `rand(1,10)` | Aléatoire (1 à 10) | `rand(1,10) // ex: 7` |
| `pow(2,3)` ou `2**3` | Puissance | `pow(2,3) // 8` |
| `sqrt(16)` | Racine carrée | `sqrt(16) // 4` |
| `is_int($x)` | Est un entier ? | `is_int(5) // true` |
| `is_float($x)` | Est un décimal ? | `is_float(5.2) // true` |
| `is_numeric($x)` | Est numérique ? | `is_numeric("10") // true` |
| `number_format($x,2,","," ")` | Formatage | `number_format(12345.678,2,","," ") // "12 345,68"` |

---

## 🔹 Arrays (tableaux)

| Fonction | Description | Exemple |
|----------|-------------|---------|
| `count($arr)` | Nombre d’éléments | `count([1,2,3]) // 3` |
| `array_push($arr,$val)` | Ajouter à la fin | `array_push($arr,"kiwi")` |
| `array_pop($arr)` | Supprimer dernier | `array_pop(["a","b","c"]) // "c"` |
| `array_unshift($arr,$val)` | Ajouter au début | `array_unshift($arr,"start")` |
| `array_shift($arr)` | Supprimer premier | `array_shift(["a","b"]) // "a"` |
| `sort($arr)` | Trier croissant | `sort([3,1,2]) // [1,2,3]` |
| `rsort($arr)` | Trier décroissant | `rsort([3,1,2]) // [3,2,1]` |
| `in_array("x",$arr)` | Vérifier valeur | `in_array("php",["js","php"]) // true` |
| `array_search("x",$arr)` | Trouver la clé | `array_search("b",["a","b"]) // 1` |
| `array_merge($a,$b)` | Fusionner | `array_merge([1,2],[3,4]) // [1,2,3,4]` |
| `array_slice($arr,1,2)` | Extraire | `array_slice([10,20,30,40],1,2) // [20,30]` |
| `array_unique($arr)` | Supprimer doublons | `array_unique([1,2,2,3]) // [1,2,3]` |
| `array_reverse($arr)` | Inverser | `array_reverse([1,2,3]) // [3,2,1]` |
| `foreach($arr as $v)` | Parcourir valeurs | `foreach(["a","b"] as $v){echo $v;}` |

---

## 🔹 Conditions

| Syntaxe | Exemple | Résultat |
|---------|---------|----------|
| `if` | ```php if ($x > 10) { echo "Grand"; } ``` | Affiche "Grand" si `$x` > 10 |
| `if ... else` | ```php if ($x > 10) { echo "Grand"; } else { echo "Petit"; } ``` | Affiche "Grand" ou "Petit" |
| `if ... elseif ... else` | ```php if ($x > 10) { echo "Grand"; } elseif ($x == 10) { echo "Égal"; } else { echo "Petit"; } ``` | Vérifie plusieurs cas |
| `switch` | ```php switch($fruit) { case "pomme": echo "Rouge"; break; case "banane": echo "Jaune"; break; default: echo "Inconnu"; } ``` | Vérifie plusieurs valeurs |

### Opérateurs utiles
- `==` égalité (valeur)  
- `===` stricte (valeur + type)  
- `!=` ou `<>` différent  
- `>` plus grand que  
- `<` plus petit que  
- `>=` plus grand ou égal  
- `<=` plus petit ou égal  
- `&&` (ET logique)  
- `||` (OU logique)  
- `!` (NON logique)  

---

## 🔹 Boucles

| Boucle | Exemple | Explication |
|--------|---------|-------------|
| `for` | ```php for ($i=0; $i<5; $i++) { echo $i; } ``` | Compte de 0 à 4 |
| `while` | ```php $i=0; while($i<5){ echo $i; $i++; } ``` | Répète tant que la condition est vraie |
| `do ... while` | ```php $i=0; do { echo $i; $i++; } while($i<5); ``` | Exécute au moins une fois |
| `foreach` | ```php foreach(["pomme","banane"] as $fruit){ echo $fruit; } ``` | Parcourt un tableau |
| `foreach (clé => valeur)` | ```php $arr=["a"=>1,"b"=>2]; foreach($arr as $k=>$v){ echo "$k=$v "; } ``` | Accès aux clés + valeurs |

---

## 🔹 PHP + HTML (affichage dans le HTML)

### Avec `echo` (tout en PHP)
```php
<?php
$fruits = ["Pomme","Banane","Orange"];
foreach($fruits as $fruit) {
    echo "<li>$fruit</li>";
}
?>
