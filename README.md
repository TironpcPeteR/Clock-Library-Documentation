# ClockLibrary

A small timer library for Roblox. You make a clock, give it a duration, start it, and it tells you when time passes, when it finishes, and everything in between. It can also drive a UI label for you.

Made by [@Tironpc](https://devforum.roblox.com/u/tironpc).

## Quick example

```lua
local ClockLibrary = require(game.ReplicatedStorage.ClockLibrary)

local Clock = ClockLibrary.CreateClock("Round_Timer", {
	UIText = RoundLabel, -- the label updates by itself
})

Clock:SetDuration(120)
Clock:Start()

Clock.OnFinish:Connect(function()
	print("round over")
end)
```

## What it does

- Countdown timers with events: Connect, Once, Wait (with timeout) and DisconnectAll
- Drives any UI object with a `.Text` property
- Pause, resume, restart, reverse, speed up or slow down
- Snapshots of a timer, and serializable state (`GetState` / `SetState`)
- Sounds (`Sound` or `AudioPlayer`)
- Modes that run a function or clean up an instance when the timer ends

## Documentation

- [Clock Library Documentation](https://github.com/PeteRTironpc/Clock-Library-Documentation/wiki/Clock-Library-Documentation)
- [ClockInstance Tutorial](https://github.com/PeteRTironpc/Clock-Library-Documentation/wiki/ClockInstance-Tutorial)
- [Patch Notes](https://github.com/PeteRTironpc/Clock-Library-Documentation/wiki/Patch-Notes)

## Version

1.2

## License

MIT. See [LICENSE](LICENSE).
