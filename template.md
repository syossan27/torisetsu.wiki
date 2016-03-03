This option can be used to select the self-made templates.

## Make Template

Create a sample template as an example.
Creating location is `~/.torisetsu/`

sample.md
```
Overview

## License

torisetsu.license

## Author

torisetsu.author
```

License is written that you specified in License Option in `torisetsu.license` .
Also, Author Name is written that you specified in Author Option in `torisetsu.author` .

Terminal
```
$ torisetsu -t sample -a author_name -l mit
```

README.md
```
Overview

## License

[MIT](http://opensource.org/licenses/mit-license.php)

## Author

[author_name](https://github.com/author_name)
```

## Note

You can be the default template by the name of the template to `default.md` .

example.
```
This template is default.
```

Terminal
```
$ torisetsu
```

README.md
```
This template is default.
```