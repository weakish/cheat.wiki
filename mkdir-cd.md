combine both mkdir and cd in a single command
 

```bash
function mcd {
mkdir -p "$@" && cd $_
}
``` 
Save it to ~/.bashrc.

```fish
function mcd
  mkdir -p $argv
  cd $argv
end

funcsave mcd
```                     
