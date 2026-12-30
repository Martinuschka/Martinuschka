```lean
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
```
