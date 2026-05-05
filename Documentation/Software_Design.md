



# Layers


```mermaid
architecture-beta
    group frontend(internet)[Frontend]
    
    service html(web)[HTML] in frontend
    service css(web)[CSS] in frontend
    service js(web)[JavaScript] in frontend
    
    html:R -- L:css
    js:R -- L:html
    
    
    group backend(server)[Backend]
    
    service db(database)[Database] in backend
    service python(server)[Python] in backend
    
    python:B -- T:db
    
    
    junction communication
    junction jscomm
    
    communication:B --> T:python{group}
    communication:T --> B:html{group}
    communication:L -- R:jscomm
    jscomm:T --> B:js{group}
    
```



## The Frontend





## The Backend


### Character Data Update Dependencies

```mermaid
---
title: Max HP
---

flowchart LR
    bonus@{ shape: rounded, label: "Endurance Bonus"}
    profession@{ shape: rounded, label: "Profession"}
    level@{ shape: rounded, label: "Level"}
    
    change@{ shape: diamond, label: "Has value changed?"}
    
    hp@{ shape: rounded, label: "Update Max HP"}

    bonus-->change
    profession-->change
    level-->change
    
    change-->|Yes|hp
```

```mermaid
---
title: Attribute Points
---

flowchart LR
    attributes@{ shape: rounded, label: "Any attribute"}
        
    change@{ shape: diamond, label: "Has value changed?"}
    
    points@{ shape: rounded, label: "Update Attribute Points"}

    attributes-->change
    
    change-->|Yes|points
```


```mermaid
---
title: Attribute Bonus
---

flowchart LR
    attribute@{ shape: rounded, label: "Any Attribute"}
    tribe@{ shape: rounded, label: "Tribe"}
    profession@{ shape: rounded, label: "Profession"}
    specialization@{ shape: rounded, label: "Specialization"}
    weapon@{ shape: rounded, label: "Weapon"}
    armor@{ shape: rounded, label: "Armor"}
    
    change@{ shape: diamond, label: "Has value changed?"}
    
    bonus@{ shape: rounded, label: "Update Attribute Bonuses"}

    attribute-->change
    tribe-->change
    profession-->change
    specialization-->change
    weapon-->change
    armor-->change
    
    change-->|Yes|bonus
```

```mermaid
---
title: Level
---

flowchart LR
    experience@{ shape: rounded, label: "Experience"}
        
    change@{ shape: diamond, label: "Has value changed?"}
    
    level@{ shape: rounded, label: "Update Level"}

    experience-->change
    
    change-->|Yes|level
```

```mermaid
---
title: Ability Points
---

flowchart LR
    bonus@{ shape: rounded, label: "Intelligence Bonus"}
    level@{ shape: rounded, label: "Level"}
        
    change@{ shape: diamond, label: "Has value changed?"}
    
    points@{ shape: rounded, label: "Update Ability Points"}

    bonus-->change
    level-->change
    
    change-->|Yes|points
```

```mermaid
---
title: Defense Bonus
---

flowchart LR
    tribe@{ shape: rounded, label: "Tribe"}
    profession@{ shape: rounded, label: "Profession"}
    specialization@{ shape: rounded, label: "Specialization"}
    weapon@{ shape: rounded, label: "Weapon"}
    armor@{ shape: rounded, label: "Armor"}
    
    change@{ shape: diamond, label: "Has value changed?"}
    
    bonus@{ shape: rounded, label: "Update Defense Bonus"}

    tribe-->change
    profession-->change
    specialization-->change
    weapon-->change
    armor-->change
    
    change-->|Yes|bonus
```




## Data Transfer


### Requesting an Edit
Frontend -> Backend
[<img align="right" src="./../Images/requesting_edit.jpg" />]
When the user makes an input, the data will be collected in js and packaged into an object/dict. It is then send to the backend and should have the following format:


```json
{
    method: 'POST',
    headers: {'Content-Type':'application/json'}
    body: {
        category_key: {
            key: value
        }
    }
}
```

The backend will only process one edit request at a time.





### Sending an Update
Backend -> Frontend
[<img align="right" src="./../Images/sending_update.jpg" />]
If the backend has to send data to the frontend the dict/object to send should have the following format:

```json
{
    'reload': False,
    'status': 'error',
    category_key: {
        key_1: value,
        key_2: value,
        key_3: value
    }
}
```

The frontend then handles the request to reload the full page, evaluates the status and processes the category_key and its data.


#### Examples from code

##### Tribe
```json
{
    'reload': False,
    'status': 'success',
    'tribe': {
        tribe_key: tribe_name,
    }
}
```

##### Profession
```json
{
    'reload': True,
    'status': 'success',
    'profession': {
        profession_key: profession_name,
    }
}
```

##### Specialization
```json
{
    'reload': False,
    'status': 'success',
    'specialization': {
        specialization_key: specialization_name,
    }
}
```

##### Attribute
```json
{
    'reload': False,
    'status': 'success',
    'attribute': {
        attribute_key: attribute_value,
        attribute_bonus_key: attribute_bonus_values_dict,
        'remaining_points': value
    }
}
```

The `attribute_bonus_values_dict` has the following data. For now this data is purely for displaying data to the user.
```json
{
    attribute_key: {
        'name': attribute_name,
        'value': bonus_value
    }
    tribe_name: bonus_value,
    profession_name: bonus_value,
    specialization_name: bonus_value,
    weapon_name: bonus_value,
    armor_name: bonus_value,
    'total_points': total_bonus_value
}
```

It is part of the data that can be accessed with the property `attribute_bonuses`.
```json
{
    attribute_bonus_key_1: {
        {...}
    },
    attribute_bonus_key_2: {
        {...}
    }
}
```


##### HP/XP history
```json
{
    'reload': True,
    'status': 'success',
}
```

##### HP/XP history
```json
{
    'reload': True,
    'status': 'success',
}
```

##### Armor
```json
{
    'reload': False,
    'status': 'success',
    'armor': {
        armor_key: armor_name,
        'id': armor_idx
    }
}
```

##### Weapon
```json
{
    'reload': False,
    'status': 'success',
    'armor': {
        weapon_key: weapon_name,
        'id': weapon_idx
    }
}
```

