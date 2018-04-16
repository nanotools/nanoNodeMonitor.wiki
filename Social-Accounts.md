You can add your social accounts to the Node Monitor so it gains more trust as everybody knows who is behind the node.

1. Choose any icon from [Font Awesome](https://fontawesome.com/icons?d=gallery&s=brands)

2. Remember the icon name below your icon e.g. *github*

![Icon](https://i.imgur.com/JBYGVwv.png)

3. Create a new line in your `config.php` with the following data:

```
$socials['ICONNAME'] = 'https://mysocial.com/NANOFAN1337';
```
Note, that you can enlarge icons by adding `fa-2x` to `ICONNAME`, e.g.

```
$socials['reddit fa-2x']
```

4. Done! 