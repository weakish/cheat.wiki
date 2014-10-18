Combine both mkdir and cd in a single command.

Bash: 

```bash
function mcd {
mkdir -p "$@" && cd $_
}
``` 
Save it to ~/.bashrc.

Fish:

```fish
function mcd
  mkdir -p $argv
  cd $argv
end

funcsave mcd
```                     
