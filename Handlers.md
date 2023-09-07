# How to create handlers?

1. Create a file in the `handlers` folder.
2. Import the **dp** from the _loader.py_ and create your own router:
```python
router = Router()
dp.include_router(router)


@router.message(CommandStart())
async def command_start_handler(message: Message) -> None:
    await message.answer(f"Hello, {hbold(message.from_user.full_name)}!")


@router.message()
async def echo_handler(message: Message, config: Settings) -> None:
    try:
        print(config)
        await message.send_copy(chat_id=message.chat.id)
    except TypeError:
        await message.answer("Nice try!")

```
3. Add import in the `handlers/__init__.py` file:
```python
from . import admin, echo  # noqa

```