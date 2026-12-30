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
  name : String := "Martin Martinuschka"
  handle : String := "@Martinuschka"
  location : String := "Berlin"

  interests : List Interest :=
    [Interest.differentProgrammingLanguages, Interest.newTechnologies]

  currentActivity : CurrentActivity :=
    CurrentActivity.lookingOpenSourceOpportunity

  collaboration : String :=
    "New ideas for sustainability and ecologic solutions"

  contact : Contact := {}

def martinuschka : Profile := {}

structure Repository where
  name : String
  description : String
  language : String
  

def githubUrl (handle : String) : String :=
  "https://github.com/" ++ handle.drop 1


theorem profileName :
    martinuschka.name = "Martin Martinuschka" := by
  rfl

theorem profileLocation :
    martinuschka.location = "Berlin" := by
  rfl

theorem profileHasBothInterests :
    Interest.differentProgrammingLanguages ∈ martinuschka.interests ∧
    Interest.newTechnologies ∈ martinuschka.interests := by
  constructor
  · simp [martinuschka]
  · simp [martinuschka]

theorem lookingForOpenSourceOpportunity :
    martinuschka.currentActivity =
      CurrentActivity.lookingOpenSourceOpportunity := by
  rfl

theorem collaborationGoal :
    martinuschka.collaboration =
      "New ideas for sustainability and ecologic solutions" := by
  rfl

theorem contactDefinition :
    martinuschka.contact.platform = "GitHub" ∧
    martinuschka.contact.handle = "@Martinuschka" := by
  constructor
  · rfl
  · rfl

theorem profileUrl :
    githubUrl martinuschka.handle =
      "https://github.com/Martinuschka" := by
  simp [martinuschka, githubUrl]
```
