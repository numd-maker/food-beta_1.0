# 🍳 FridgeChef (냉장고 파먹기 쉐프)

Choose ingredients you have at home and find dishes that use at least two of them.

[Open the live demo](https://food-beta1.netlify.app/)

<img src="docs/screenshots/app.png" width="390" alt="The recipe list for seven ingredients, including rolled omelet, fried rice and soy sauce egg rice.">

*The recipe list for seven ingredients, including rolled omelet, fried rice and soy sauce egg rice.*

## ✨ Features

* Browse ingredients in five groups and add each one at most once.
* Find dishes with at least two matching ingredients in the built-in recipe list.
* Check the full ingredient list on each result and start a new search.

## 🛠️ Built With

HTML, JavaScript and Tailwind CSS.

## How it works

The recipe filter counts the overlap between two lists. A recipe with two matches qualifies even if it still needs other ingredients. Listing the full recipe lets the cook spot what is missing.

## Try it

Tap **➕**, choose `쌀` (rice) and `달걀` (egg), close the picker and press **요리 추천받기**. Fried rice appears even before you add onion or soy sauce.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.
