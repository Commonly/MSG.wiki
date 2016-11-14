# Permissions
  msg.chat.*:
    description: All chat commands.
    default: op
    children:
      msg.chat.toggle: true
      msg.chat.talk: true
  msg.chat.talk:
    description: Talk when chat is muted.
    default: op
  msg.options.*:
    description: All option commands.
    default: op
    children:
      msg.options: true
      msg.options.gui: true
  msg.user:
    description: User commands.
    default: true
    children:
      msg.msg: true
      msg.reply: true
  msg.help:
    description: Help for message permission.
    default: true
  msg.staffchat.see:
    description: See the staffchat.
    default: op