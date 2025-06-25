# JSON Templates

NeoEssentials uses JSON files for complex template configuration, particularly for the tablist system. This page explains how to work with these JSON template files.

## File Locations

The JSON template files are stored in the main `neoessentials/` directory at your server root:

- `neoessentials/templates.json` - Contains tablist templates and boss bar configurations
- `neoessentials/animations.json` - Contains animation definitions

## Templates.json Structure

The `templates.json` file has the following structure:

```json
{
  "templates": {
    "headers": [ ... ],
    "footers": [ ... ]
  },
  "groups": {
    "groupname": {
      "headers": [ ... ],
      "footers": [ ... ]
    }
  },
  "bossbars": {
    "global": [ ... ],
    "groups": {
      "groupname": [ ... ]
    }
  },
  "metadata": {
    "schemaVersion": "1.0",
    "description": "NeoEssentials Tablist Templates"
  }
}
```

### Global Templates

The `templates` section defines headers and footers shown to all players:

```json
"templates": {
  "headers": [
    "&6&l✦ &b&lNeoEssentials Server &6&l✦",
    "&eWelcome, &a%player%&e!",
    "&eOnline players: &a%online%/%max%"
  ],
  "footers": [
    "&eBalance: &a%balance% coins",
    "&eWebsite: &awww.example.com",
    "&eThanks for playing!"
  ]
}
```

### Group-Specific Templates

The `groups` section defines headers and footers for specific permission groups:

```json
"groups": {
  "admin": {
    "headers": [
      "&4&l★ &c&lAdmin Panel &4&l★",
      "&cServer TPS: &f%tps%"
    ],
    "footers": [
      "&cAdmin Command Help: &f/neoessentials help"
    ]
  },
  "vip": {
    "headers": [
      "&6&l⚜ &e&lVIP Perks Active &6&l⚜"
    ],
    "footers": [
      "&6VIP Balance: &e%balance% coins"
    ]
  }
}
```

### Boss Bars

The `bossbars` section defines boss bars to display:

```json
"bossbars": {
  "global": [
    "{color:red}{style:progress}{progress:1.0}Server TPS: %tps%",
    "{color:green}{style:notched_6}{progress:0.8}Welcome to the server!"
  ],
  "groups": {
    "admin": [
      "{color:purple}{style:progress}{progress:1.0}Admin Mode Active"
    ],
    "vip": [
      "{color:gold}{style:progress}{progress:1.0}VIP Status Active"
    ]
  }
}
```

## Animations.json Structure

The `animations.json` file has this structure:

```json
{
  "metadata": {
    "version": "1.0.0",
    "description": "NeoEssentials Tablist Animations"
  },
  "animations": {
    "animationName": {
      "change-interval": 50,
      "texts": [ ... ]
    }
  },
  "gradients": {
    "gradientName": {
      "colors": [ ... ],
      "steps": 15
    }
  }
}
```

### Animation Definitions

The `animations` section defines custom text animations:

```json
"animations": {
  "rainbow": {
    "change-interval": 30,
    "texts": [
      "&#FF0000R&#FF7F00a&#FFFF00i&#00FF00n&#0000FFb&#4B0082o&#9400D3w",
      "&#FF7F00R&#FFFF00a&#00FF00i&#0000FFn&#4B0082b&#9400D3o&#FF0000w",
      "&#FFFF00R&#00FF00a&#0000FFi&#4B0082n&#9400D3b&#FF0000o&#FF7F00w"
    ]
  }
}
```

### Gradient Definitions

The `gradients` section defines color gradients:

```json
"gradients": {
  "evening_sky": {
    "colors": [
      "#1E2A5E",
      "#493267",
      "#FB5858",
      "#D68060"
    ],
    "steps": 15
  }
}
```

## YML Format (Alternative)

You can also use YAML format for templates and animations. The structure is identical but uses YAML syntax:

**templates.yml example:**
```yaml
templates:
  headers:
    - '&6&l✦ &b&lNeoEssentials Server &6&l✦'
    - '&eWelcome, &a%player%&e!'
  footers:
    - '&eBalance: &a%balance% coins'
groups:
  admin:
    headers:
      - '&4&l★ &c&lAdmin Panel &4&l★'
    footers:
      - '&cAdmin Command Help: &f/neoessentials help'
```

If both JSON and YML files exist, the JSON files take precedence.

## Special Features

### Multi-line Text

You can create multi-line text using the `\n` character:

```json
"headers": [
  "&6&l✦ &b&lNeoEssentials Server &6&l✦\n&eWelcome, &a%player%&e!"
]
```

This will display as:
```
✦ NeoEssentials Server ✦
Welcome, PlayerName!
```

### Boss Bar Properties

Boss bars use a special syntax:

```json
"{color:red}{style:progress}{progress:1.0}Server TPS: %tps%"
```

- **color**: pink, blue, red, green, yellow, purple, white
- **style**: progress, notched_6, notched_10, notched_12, notched_20
- **progress**: Value between 0.0 and 1.0 or placeholder

### Using Animations in Templates

You can embed animations in templates:

```json
"headers": [
  "{animation:rainbow}Welcome to the server{/animation}",
  "Player: %player%"
]
```

## Loading Priority

Templates and animations are loaded in this order:

1. JSON files (`neoessentials/templates.json`, `neoessentials/animations.json`)
2. YML files (`neoessentials/templates.yml`, `neoessentials/animations.yml`) if JSON not found
3. Legacy files in the config directory (for backward compatibility)
4. Default templates from mod resources if no custom files are found

## Validation and Troubleshooting

If your JSON is invalid:

1. Check the server logs for parsing errors
2. Validate your JSON using an online tool like [JSONLint](https://jsonlint.com/)
3. Fix any syntax issues (missing commas, unbalanced brackets, etc.)
4. Reload with `/neoessentials tablist reload`

## Examples

### Simple Server Info Template

```json
{
  "templates": {
    "headers": [
      "&6&l✦ &b&lNeoEssentials Server &6&l✦",
      "&eWelcome, &a%player%&e!"
    ],
    "footers": [
      "&eOnline: &a%online%/%max% &7| &eUptime: &a%uptime%"
    ]
  }
}
```

### Advanced Template with Groups and Boss Bars

```json
{
  "templates": {
    "headers": ["&eWelcome to the server!"],
    "footers": ["&eVisit our website: &awww.example.com"]
  },
  "groups": {
    "admin": {
      "headers": [
        "&4&l★ &c&lAdmin Panel &4&l★",
        "&cServer TPS: &f%tps%"
      ],
      "footers": [
        "&cMemory: &f%memory_used%&c/&f%memory_max% MB"
      ]
    }
  },
  "bossbars": {
    "global": [
      "{color:green}{style:progress}{progress:1.0}Welcome to NeoEssentials!"
    ],
    "groups": {
      "admin": [
        "{color:red}{style:progress}{progress:%tps/20%}TPS: %tps%"
      ]
    }
  }
}
```

For more detailed information, see the [JSON Templates Guide](https://github.com/ZeroG-Network/NeoEssentials/wiki/JSON-Templates-Guide) and [TOML to JSON Migration](https://github.com/ZeroG-Network/NeoEssentials/wiki/TOML-to-JSON-Migration) pages.
