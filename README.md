```python
from enum import Enum
from dataclasses import dataclass, field
from typing import List


class Interest(str, Enum):
    PROGRAMMING_LANGUAGES = "Experimenting with different programming languages"
    TECHNOLOGIES = "Exploring different technologies"


class CurrentActivity(str, Enum):
    OPEN_SOURCE = "Investigate open source opportunities"


@dataclass(frozen=True)
class Contact:
    platform: str = "GitHub"
    handle: str = "@Martinuschka"


@dataclass
class Profile:
    handle: str = "@Martinuschka"
    interests: List[Interest] = field(
        default_factory=lambda: [
            Interest.PROGRAMMING_LANGUAGES,
            Interest.TECHNOLOGIES,
        ]
    )
    current_activity: CurrentActivity = CurrentActivity.OPEN_SOURCE
    collaboration: str = "New ideas for sustainability and ecologic solutions"
    contact: Contact = field(default_factory=Contact)

    @property
    def github_url(self) -> str:
        handle = self.handle.removeprefix("@")
        return f"https://github.com/{handle}"


martinuschka = Profile()
```
