## Props

Business related data of tests should be loaded as props in SnowyOwl, every entities can be independent to each other which are mainly written in *.yml files. 

*user.yml*
```
full_name: snowy owl
email: snowy_owl@exploratory.test
first_name: snowy
last_name: owl
```

SnowyOwl will generate *filename* value object in the context around any tests, so that user may get whatever data they want.

```ruby
user.full_name
#snowy owl
user.email
#snowy_owl@exploratory.test
user.first_name
#snowy
user.last_name
#owl
```

## Determinations

Determinations are mini scenarios which are commonly shared amongst many large scenarios. Determinations should be self proofreading so that can be reused as much as possible.

```ruby
  SnowyOwl::Determinations.determine('user login') do |determine_title, user_info| 
    #Has user already logged in? If yes then return.
    #User login with user_info.
    #Has user already logged in? If yes then return, if no then raise an error.
  end
``` 

## Plots

Plots are normal scenarios than determinations, it shows a snippet but complete business flow code.

```ruby
  SnowyOwl::Plots.write('user register') do
    #User register
  end
```

## Play books

Play books are collection of plots, which defines the sequence of plots and how to organize many plots.

*play_book.yml*
```
- plot_name: user register
- plot_name: user login
```