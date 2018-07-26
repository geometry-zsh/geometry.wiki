# share a screenshot and config for your prompt

# @jedahan

<img width="622" alt="jedahan" src="https://user-images.githubusercontent.com/32407/43272869-06f59f84-90c9-11e8-9ff4-a27944fde965.png">

```zsh
export PROMPT_GEOMETRY_COLORIZE_SYMBOL=true
export PROMPT_GEOMETRY_EXEC_TIME=true
export GEOMETRY_TIME_NEUTRAL='yellow'
export GEOMETRY_PLUGIN_HYDRATE_SYMBOL=
export GEOMETRY_PLUGIN_SEPARATOR=' '

export GEOMETRY_PROMPT_PLUGINS_PRIMARY=(path hostname)
export GEOMETRY_PROMPT_PLUGINS_SECONDARY=(exec_time todo git rustup hydrate)
export GEOMETRY_PLUGIN_HYDRATE_BINDKEY='^L'

if [[ ! -f ~/.zr/init.zsh ]] || [[ ~/.zshrc -nt ~/.zr/init.zsh ]]; then
  zr load \
    jedahan/geometry-hydrate \
    jedahan/geometry-todo \
    geometry-zsh/geometry
fi
source ~/.zr/init.zsh
```