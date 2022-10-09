# Command Line Interface

## Clickomat can fully be used as CLI


### Usage directly inside your case directory:
It is assumed that you have a clicklist called `t1.txt` and an image folder with your targets in that directory

```
$ clickomat
```

If you start Clickomat from outside the case directory use

```
$ clickomat -p [path/to/your/clicklist]
```

You can further specify the command by override the default values like this

```
$ clickomat -p [path/to/your/clicklist] -c clicklist.txt -i myImagefolderName
```


### Options:
```
  -version, -v, --version           show version number

  -path, -p, --path                 set path of case, default: `.`

  -clicklist, -c, --clicklist       set clicklist file of case, default:`t1.txt`

  -images, -i, --images             set image directory of case, default: `images`

  -confidence, -co, --confidence    set the accuracy of target detection -
                                    only values from 0.0 to 1.0 allowed, default: 0.95

  -autoswitch, -a, --autoswitch     if set Clickomat will switch back to terminal
                                    after execution, default: False

  -silent, -s, --silent             if set Clickomat gives no terminal feedback,
                                    default: False

  -step, -st, --step                set the pause length between each command, default: 0.06

  -noswitch, -n, --noswitch         if set Clickomat will not execute switch commands
                                    unless they are marked with `!`

  -pos, --pos                       shows current mouse coordinates and copies
                                    to clipboard (in clickscript format) on keypress

  -help, -h, --help                 Show help
```

For example if you dont want the verbose mode (which is default) turn it off by typing `-s` or `-silent`

```
$ clickomat -p [path/to/your/clicklist] -c clicklist.txt -i myImagefolderName -s
```

Or if you want the accuracy of the target search less strict use `-co` or `-confidence` like this:

```
$ clickomat -p [path/to/your/clicklist] -c clicklist.txt -i myImagefolderName -co 0.6
```