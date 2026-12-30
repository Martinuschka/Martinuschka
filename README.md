```lean
inductive Interest
  | programmingLanguages
  | technologies

inductive CurrentActivity
  | openSource

structure Contact where
  platform : String := "GitHub"
  handle : String := "@Martinuschka"

structure Profile where
  handle : String := "@Martinuschka"
  interests : List Interest :=
    [Interest.programmingLanguages, Interest.technologies]
  currentActivity : CurrentActivity := CurrentActivity.openSource
  collaboration : String :=
    "New ideas for sustainability and ecologic solutions"
  contact : Contact := {}

def martinuschka : Profile := {}

def githubUrl (handle : String) : String :=
  "https://github.com/" ++ handle.drop 1

#eval githubUrl martinuschka.handle
```
