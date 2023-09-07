AIogram official [documentation](https://docs.aiogram.dev/en/dev-3.x/dispatcher/filters/magic_filters.html).

# How to create filters?

1. In the `filters` folder create the file and add your code:

```python
from typing import Union

from aiogram.filters import BaseFilter
from aiogram.types import Message


class ChatTypeFilter(BaseFilter):
    def __init__(self, chat_type: Union[str, list]):
        self.chat_type = chat_type

    async def __call__(self, message: Message) -> bool:
        if isinstance(self.chat_type, str):
            return message.chat.type == self.chat_type
        else:
            return message.chat.type in self.chat_type
```

2. Add filter to the router:

```python
router.message.filter(IsAdminFilter(353057906))
```

3. Add filter to the handlers:

```python
@router.message(
    ChatTypeFilter(chat_type=["group", "supergroup"]),
    Command(commands=["dice"]),
)
```

# How to get the data from the filter?

`filters/find_usernames.py`

```python
from typing import Union, Dict, Any

from aiogram.filters import BaseFilter
from aiogram.types import Message


class HasUsernamesFilter(BaseFilter):
    async def __call__(self, message: Message) -> Union[bool, Dict[str, Any]]:
        entities = message.entities or []

        found_usernames = [
            item.extract_from(message.text) for item in entities
            if item.type == "mention"
        ]

        if len(found_usernames) > 0:
            return {"usernames": found_usernames}
        return False
```

`handlers/usernames.py`

```python
from typing import List

from aiogram import Router, F
from aiogram.types import Message

from filters.find_usernames import HasUsernamesFilter

router = Router()


@router.message(
    F.text,
    HasUsernamesFilter()
)
async def message_with_usernames(
        message: Message,
        usernames: List[str]
):
    await message.reply(
        f'Thanks! Here are usernames '
        f'{", ".join(usernames)}'
    )
```

# Magic filters

```python
from aiogram import F

# Здесь F - это message
@router.message(F.photo)
async def photo_msg(message: Message):
    await message.answer("This is image!")
```

Some examples:

```python
router.message.filter(F.chat.type.in_({"group", "supergroup"}))

F.content_type.in_({'text', 'sticker', 'photo'}) or F.photo | F.text | F.sticker

from aiogram.types import Message, PhotoSize

@router.message(F.photo[-1].as_("largest_photo"))
async def forward_from_channel_handler(message: Message, largest_photo: PhotoSize) -> None:
    print(largest_photo.width, largest_photo.height)

from aiogram import F
from aiogram.types import Message, Chat

@router.message(F.forward_from_chat[F.type == "channel"].as_("channel"))
async def forwarded_from_channel(message: Message, channel: Chat):
    await message.answer(f"This channel's ID is {channel.id}")
```


