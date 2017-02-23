Space-vim uses the **Layer** concept to organize some useful vim configuration fragments, which originated from spacemacs.

```
├── layers
    └── +lang
        └── python
            ├── README.md
            ├── config.vim
            └── packages.vim
```

All the layers are populated under *layers/+foo* directory, where *+foo* is called a topic, e.g., *+lang*.  

Each layer has parallel composition.

- `packages.vim`
Add some necessary vim plugins to obtain the layer functionality. For `Exclude`, `MP` should replace `Plug` command.

- `config.vim`
Add some layer-specific settings.

- `README.md`

If you want to add a new Layer, choose a topic (or new a topic) *+foo* and create a directory with the above three Layer components in *layers/+foo* directory. Then the Layer will be detected automatically when startup.
