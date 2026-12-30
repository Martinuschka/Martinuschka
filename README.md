```lean
inductive Interest
  | differentProgrammingLanguages
  | newTechnologies

inductive CurrentActivity
  | lookingOpenSourceOpportunity

structure Contact where
  platform : String := "GitHub"
  handle : String := "@Martinuschka"

structure Profile where
  handle : String := "@Martinuschka"
  interests : List Interest :=
    [Interest.differentProgrammingLanguages, Interest.newTechnologies]
  currentActivity : CurrentActivity := CurrentActivity.lookingOpenSourceOpportunity
  collaboration : String :=
    "New ideas for sustainability and ecologic solutions"
  contact : Contact := {}

def martinuschka : Profile := {}

def githubUrl (handle : String) : String :=
  "https://github.com/" ++ handle.drop 1

#eval githubUrl martinuschka.handle
```
