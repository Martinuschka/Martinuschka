```lean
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
