--!strict
--!optimize 2

--[[
+---------------------------------------------------+
|           A E T H E R   F L Y   v5.6.1            |
|         ---  By codeR  ---  (2026+ Spec)          |
+---------------------------------------------------+

v5.6.1 Fixes:
- Public API now supports both colon (:) and dot (.) calls seamlessly.
- StealthController now properly suppresses Jumping / JumpPower / JumpHeight
  to prevent mobile TouchJump conflicts during Stealth flight.
- mount() prioritizes gethui() -> CoreGui -> PlayerGui for executors.
- Flight & settle loops bind to PreSimulation (fallback Heartbeat) with
  smoothed M4 rotation interpolation for mobile frame pacing.

API: getgenv().AetherFly (supports both : and .)
  .version
  :toggle(), :setFlying(on, instant), :destroy()
  :setSpeed(n), :setMethod(n), :setStealth(on), :setTheme(n)
  :getStats(), :getStealthState(), :getConfig()
  :clearDiagnostics(), :runSelfTests()
]]

type ThemeEntry = {
    name: string,
    color: Color3,
}

type PhysicsState = "idle" | "active" | "retrying" | "fallback"

type DiagStats = {
    enabled: boolean,
    fps: number,
    frameMs: number,
    vel: number,
    target: number,
    method: number,
    warnings: number,
    physicsOk: boolean,
    effective: boolean,
    physicsState: PhysicsState,
    failCount: number,
    fallback: boolean,
    stealth: boolean,
    envelope: string,
}

type PhysicsObj = {
    attach: Attachment?,
    lv: LinearVelocity?,
    vf: VectorForce?,
    ap: AlignPosition?,
    ao: AlignOrientation?,
    hoverPos: Vector3?,
}

type PhysicsAdapter = {
    name: string,
    needsAttachment: boolean?,
    setup: (root: BasePart, att: Attachment?) -> PhysicsObj?,
    apply: (obj: PhysicsObj, root: BasePart, v: Vector3, target: CFrame?, dt: number) -> boolean,
    teardown: (obj: PhysicsObj) -> (),
}

type SelfTestResult = {
    name: string,
    passed: boolean,
    detail: string,
}

local ENV: { [string]: any } = if typeof(getgenv) == "function" then (getgenv :: any)() else _G
local TAG = "[AetherFly]"
local VERSION = "5.6.1"
local SCHEMA_VERSION = 2

if ENV.__AetherFlyDestroy then
    pcall(ENV.__AetherFlyDestroy)
    ENV.__AetherFlyDestroy = nil
end
if ENV.__AetherFlyEarlyCleanup then
    pcall(ENV.__AetherFlyEarlyCleanup)
    ENV.__AetherFlyEarlyCleanup = nil
end

local function boot()
    ----------------------------------------------------------------------
    -- SERVICES
    ----------------------------------------------------------------------
    local Players      = game:GetService("Players")
    local RunService   = game:GetService("RunService")
    local UIS          = game:GetService("UserInputService")
    local TweenService = game:GetService("TweenService")
    local HttpService  = game:GetService("HttpService")
    local KC           = Enum.KeyCode
    local PHYS_STEP: RBXScriptSignal = (RunService :: any).PreSimulation or RunService.Heartbeat

    local LP = Players.LocalPlayer
    if not LP then
        warn(`{TAG} LocalPlayer missing`)
        return
    end

    ----------------------------------------------------------------------
    -- DETERMINISTIC SCOPE (COROUTINE.RUNNING & SELF-SAFE CLEAR)
    ----------------------------------------------------------------------
    local destroyed = false
    local TaskEpoch = 0

    local Scope = {
        conns       = {} :: { RBXScriptConnection },
        char        = {} :: { RBXScriptConnection },
        transient   = {} :: { [RBXScriptConnection]: boolean },
        threads     = {} :: { [thread]: boolean },
        charThreads = {} :: { [thread]: boolean },
    }

    function Scope:bind(sig: RBXScriptSignal, fn: (...any) -> ()): RBXScriptConnection
        local c = sig:Connect(fn)
        self.conns[#self.conns + 1] = c
        return c
    end

    function Scope:bindChar(sig: RBXScriptSignal, fn: (...any) -> ()): RBXScriptConnection
        local c = sig:Connect(fn)
        self.char[#self.char + 1] = c
        return c
    end

    function Scope:trackTransient(c: RBXScriptConnection): RBXScriptConnection
        self.transient[c] = true
        return c
    end

    function Scope:untrackTransient(c: RBXScriptConnection?)
        if c then
            pcall(function() c:Disconnect() end)
            self.transient[c] = nil
        end
    end

    function Scope:cancelThread(th: thread?)
        if not th then return end
        self.threads[th] = nil
        self.charThreads[th] = nil
        if th ~= coroutine.running() then
            pcall(task.cancel, th)
        end
    end

    function Scope:spawn(fn: (...any) -> (), ...: any): thread?
        if destroyed then return nil end
        local epoch = TaskEpoch
        local args = table.pack(...)
        local th = task.spawn(function()
            local selfTh = coroutine.running()
            self.threads[selfTh] = true
            if TaskEpoch == epoch and not destroyed then
                local ok, err = pcall(fn, table.unpack(args, 1, args.n))
                if not ok then
                    warn(`{TAG} task error: {tostring(err)}`)
                end
            end
            self.threads[selfTh] = nil
        end)
        if coroutine.status(th) == "dead" then
            self.threads[th] = nil
        end
        return th
    end

    function Scope:spawnChar(fn: (...any) -> (), ...: any): thread?
        if destroyed then return nil end
        local epoch = TaskEpoch
        local args = table.pack(...)
        local th = task.spawn(function()
            local selfTh = coroutine.running()
            self.charThreads[selfTh] = true
            if TaskEpoch == epoch and not destroyed then
                local ok, err = pcall(fn, table.unpack(args, 1, args.n))
                if not ok then
                    warn(`{TAG} char task error: {tostring(err)}`)
                end
            end
            self.charThreads[selfTh] = nil
        end)
        if coroutine.status(th) == "dead" then
            self.charThreads[th] = nil
        end
        return th
    end

    function Scope:delay(delaySec: number, fn: () -> ()): thread?
        if destroyed then return nil end
        local epoch = TaskEpoch
        local th = task.delay(delaySec, function()
            local selfTh = coroutine.running()
            self.threads[selfTh] = nil
            if TaskEpoch ~= epoch or destroyed then return end
            local ok, err = pcall(fn)
            if not ok then
                warn(`{TAG} scheduled task: {tostring(err)}`)
            end
        end)
        if coroutine.status(th) ~= "dead" then
            self.threads[th] = true
        end
        return th
    end

    function Scope:clearChar()
        for _, c in self.char do
            pcall(function() c:Disconnect() end)
        end
        table.clear(self.char)
        local running = coroutine.running()
        for th in table.clone(self.charThreads) do
            if th ~= running then
                self.charThreads[th] = nil
                pcall(task.cancel, th)
            end
        end
    end

    function Scope:clearAll()
        self:clearChar()
        for _, c in self.conns do
            pcall(function() c:Disconnect() end)
        end
        table.clear(self.conns)
        for c in self.transient do
            pcall(function() c:Disconnect() end)
        end
        table.clear(self.transient)
        local running = coroutine.running()
        for th in table.clone(self.threads) do
            if th ~= running then
                self.threads[th] = nil
                pcall(task.cancel, th)
            end
        end
    end

    ----------------------------------------------------------------------
    -- MATH, FONT & LOGGING UTILITIES
    ----------------------------------------------------------------------
    local logged: { [string]: boolean } = {}
    local function log(msg: string, once: boolean?)
        if once then
            if logged[msg] then return end
            logged[msg] = true
        end
        warn(`{TAG} {msg}`)
    end

    local function isFinite(n: unknown): boolean
        return type(n) == "number" and n == n and n ~= math.huge and n ~= -math.huge
    end

    local function clamp(v: number, a: number, b: number): number
        return if v < a then a elseif v > b then b else v
    end

    local function expSmooth(rate: number, dt: number): number
        return 1 - math.exp(-rate * dt)
    end

    local function safeUnit(v: Vector3): (Vector3, number)
        local m = v.Magnitude
        if m > 1e-4 then
            return v / m, m
        end
        return Vector3.zero, 0
    end

    local function makeFont(family: string, weight: Enum.FontWeight, fallback: Enum.Font): Font
        local ok, f = pcall(Font.fromName, family, weight)
        if ok and typeof(f) == "Font" then
            return f
        end
        return Font.fromEnum(fallback)
    end

    local FONT_BOLD  = makeFont("BuilderSans", Enum.FontWeight.Bold, Enum.Font.GothamBold)
    local FONT_MED   = makeFont("BuilderSans", Enum.FontWeight.Medium, Enum.Font.GothamMedium)
    local FONT_BLACK = makeFont("BuilderSans", Enum.FontWeight.ExtraBold, Enum.Font.GothamBlack)
    local FONT_MONO  = makeFont("BuilderMono", Enum.FontWeight.Regular, Enum.Font.Code)

    ----------------------------------------------------------------------
    -- IMMUTABLE CONSTANTS, THEMES & CONFIG
    ----------------------------------------------------------------------
    local THEMES: { ThemeEntry } = table.freeze({
        table.freeze({ name = "CYAN",    color = Color3.fromRGB(0, 229, 255) }),
        table.freeze({ name = "VIOLET",  color = Color3.fromRGB(168, 85, 247) }),
        table.freeze({ name = "EMERALD", color = Color3.fromRGB(16, 185, 129) }),
        table.freeze({ name = "AMBER",   color = Color3.fromRGB(245, 158, 11) }),
        table.freeze({ name = "ROSE",    color = Color3.fromRGB(244, 63, 94) }),
    }) :: { ThemeEntry }

    local C = table.freeze({
        Bg     = Color3.fromRGB(8, 8, 11),
        Card   = Color3.fromRGB(16, 16, 21),
        CardHi = Color3.fromRGB(26, 26, 33),
        Track  = Color3.fromRGB(34, 34, 42),
        Text   = Color3.fromRGB(240, 240, 246),
        Dim    = Color3.fromRGB(130, 130, 144),
        Off    = Color3.fromRGB(255, 69, 96),
        White  = Color3.new(1, 1, 1),
        Warn   = Color3.fromRGB(255, 200, 0),
    })

    local DEFAULTS = table.freeze({
        Speed = 60, Min = 1, Cap = 2500, Step = 5,
        Smooth = 10, Stop = 6, Turn = 18,
        Tilt = 0.3, Pitch = 1, MaxPitch = 1.2, Brake = 7,
        Theme = 1, Key = KC.F, Collapsed = false,
        Stealth = false,
        StealthCap = 85, StealthMin = 25, StealthMax = 200,
        StealthCeiling = 500, StealthVoid = -80,
        Method = 1, Diag = false,
    })

    local CFG = table.clone(DEFAULTS) :: any

    local reservedMap: { [Enum.KeyCode]: boolean } = {}
    for _, k in {
        KC.W, KC.A, KC.S, KC.D, KC.Space, KC.E, KC.Q, KC.LeftControl,
        KC.Equals, KC.Minus, KC.KeypadPlus, KC.KeypadMinus,
        KC.RightShift, KC.Escape, KC.Tab, KC.Slash, KC.Return,
        KC.Backspace, KC.Unknown,
    } do
        reservedMap[k] = true
    end
    local RESERVED = table.freeze(reservedMap)

    local W, H_MIN, H_FULL = 236, 38, 330
    local posX: number? = nil
    local posY: number? = nil

    ----------------------------------------------------------------------
    -- VERSIONED PERSISTENCE (STRICT FUTURE-SCHEMA LOCK)
    ----------------------------------------------------------------------
    local SAVE = "AetherFly_codeR_v5.json"
    local fsWrite = (ENV.writefile or writefile) :: ((string, string) -> ())?
    local fsRead  = (ENV.readfile or readfile) :: ((string) -> string)?
    local fsExist = (ENV.isfile or isfile) :: ((string) -> boolean)?
    local canFS = typeof(fsWrite) == "function" and typeof(fsRead) == "function" and typeof(fsExist) == "function"
    local futureSchemaLocked = false

    local function resolveKeyCode(name: string): Enum.KeyCode?
        local ok, kc = pcall(function()
            return (KC :: any):FromName(name)
        end)
        if ok and typeof(kc) == "EnumItem" then
            return kc :: Enum.KeyCode
        end
        local ok2, legacy = pcall(function()
            return (KC :: any)[name]
        end)
        if ok2 and typeof(legacy) == "EnumItem" then
            return legacy :: Enum.KeyCode
        end
        return nil
    end

    local function loadSettings()
        if not canFS or not fsExist or not fsRead then return end
        local okEx, exists = pcall(fsExist, SAVE)
        if not (okEx and exists) then return end
        local okR, raw = pcall(fsRead, SAVE)
        if not okR or type(raw) ~= "string" then return end
        local okJ, data = pcall(HttpService.JSONDecode, HttpService, raw)
        if not okJ or type(data) ~= "table" then
            log("corrupt settings file ignored; using defaults", true)
            return
        end

        local fileSchema = if isFinite(data.schemaVersion) then math.floor(data.schemaVersion) else 1
        if fileSchema > SCHEMA_VERSION then
            futureSchemaLocked = true
            log(`settings schema v{fileSchema} > supported v{SCHEMA_VERSION}; file write-locked`, true)
            return
        end

        if isFinite(data.Speed) then
            CFG.Speed = clamp(math.floor(data.Speed), CFG.Min, CFG.Cap)
        end
        if isFinite(data.Theme) and THEMES[data.Theme] then
            CFG.Theme = data.Theme
        end
        if type(data.Key) == "string" then
            local kc = resolveKeyCode(data.Key)
            if kc and kc.Value < 1000 and not RESERVED[kc] then
                CFG.Key = kc
            end
        end
        if isFinite(data.X) and isFinite(data.Y) then
            posX, posY = data.X, data.Y
        end
        if type(data.Collapsed) == "boolean" then CFG.Collapsed = data.Collapsed end
        if type(data.Stealth)   == "boolean" then CFG.Stealth   = data.Stealth end
        if isFinite(data.Method) then
            CFG.Method = clamp(math.floor(data.Method), 1, 4)
        end
        if type(data.Diag) == "boolean" then CFG.Diag = data.Diag end
        if isFinite(data.StealthCap) then
            CFG.StealthCap = clamp(data.StealthCap, CFG.StealthMin, CFG.StealthMax)
        end
    end
    loadSettings()

    local collapsed = CFG.Collapsed
    local accent    = THEMES[CFG.Theme].color
    local saveToken = 0

    local function writeNow()
        if not canFS or not fsWrite or futureSchemaLocked then return end
        local data = {
            schemaVersion = SCHEMA_VERSION,
            appVersion = VERSION,
            Speed = CFG.Speed,
            Theme = CFG.Theme,
            Key = CFG.Key.Name,
            X = if isFinite(posX) then posX else nil,
            Y = if isFinite(posY) then posY else nil,
            Collapsed = collapsed,
            Stealth = CFG.Stealth,
            Method = CFG.Method,
            Diag = CFG.Diag,
            StealthCap = CFG.StealthCap,
        }
        local ok, err = pcall(function()
            fsWrite(SAVE, HttpService:JSONEncode(data))
        end)
        if not ok then
            log(`save failed: {tostring(err)}`, true)
        end
    end

    local function saveDebounced()
        if futureSchemaLocked then return end
        saveToken += 1
        local my = saveToken
        Scope:delay(0.8, function()
            if my == saveToken then writeNow() end
        end)
    end

    ----------------------------------------------------------------------
    -- RUNTIME STATE & COLLISION-AWARE SPATIAL QUERY
    ----------------------------------------------------------------------
    local flying  = false
    local engaged = false
    local vel     = Vector3.zero
    local cHum: Humanoid? = nil
    local cRoot: BasePart? = nil
    local prevPS: boolean? = nil
    local heading: Vector3? = nil
    local groundK = 1

    local uiUp, uiDown = 0, 0
    local held: { [Enum.KeyCode]: boolean } = {}
    local releasers: { () -> () } = {}
    local pads: { Enum.UserInputType } = {}
    local controls: any = nil
    local protectHum: Humanoid? = nil
    local protectSaved: { [Enum.HumanoidStateType]: boolean }? = nil

    local setFly: (on: boolean, instant: boolean?) -> ()
    local setUI: () -> ()
    local release: () -> ()
    local restoreStates: () -> ()
    local destroy: () -> ()
    local notify: (msg: string) -> ()
    local refreshStealth: () -> ()
    local refreshMethod: () -> ()
    local refreshDiag: () -> ()
    local refreshKey: () -> ()
    local refreshTheme: () -> ()
    local refreshSpeed: () -> ()
    local gui: ScreenGui
    local main: Frame
    local uiScale: UIScale
    local shimmer: Tween

    local rayParams = RaycastParams.new()
    rayParams.FilterType = Enum.RaycastFilterType.Exclude
    rayParams.RespectCanCollide = true

    local overlapParams = OverlapParams.new()
    overlapParams.FilterType = Enum.RaycastFilterType.Exclude
    overlapParams.RespectCanCollide = true
    overlapParams.MaxParts = 1

    local function setSpatialFilter(ch: Instance?)
        local list = if ch then { ch } else {}
        rayParams.FilterDescendantsInstances = list
        overlapParams.FilterDescendantsInstances = list
    end

    local function isPathBlocked(origin: Vector3, unitDir: Vector3, dist: number): boolean
        local okOverlap, hits = pcall(function()
            return workspace:GetPartBoundsInRadius(origin + unitDir * 1.4, 1.6, overlapParams)
        end)
        if okOverlap and type(hits) == "table" and #hits > 0 then
            return true
        end
        local okSphere, hit = pcall(function()
            return (workspace :: any):Spherecast(origin, 1.35, unitDir * dist, rayParams)
        end)
        if okSphere then
            return hit ~= nil
        end
        return workspace:Raycast(origin, unitDir * dist, rayParams) ~= nil
    end

    local function getChar(): (Model?, Humanoid?, BasePart?)
        local ch = LP.Character
        if not ch then return nil, nil, nil end
        local hum = ch:FindFirstChildOfClass("Humanoid")
        local root = (ch:FindFirstChild("HumanoidRootPart") or (hum and hum.RootPart)) :: BasePart?
        if hum and root and root.Parent then
            return ch, hum, root
        end
        return nil, nil, nil
    end

    ----------------------------------------------------------------------
    -- TELEMETRY / DIAG
    ----------------------------------------------------------------------
    local MAX_SAMPLES = 60
    local Diag = {
        enabled = CFG.Diag,
        ring = table.create(MAX_SAMPLES, 0),
        head = 0, count = 0, sum = 0,
        stats = {
            enabled = CFG.Diag,
            fps = 0, frameMs = 0, vel = 0, target = CFG.Speed,
            method = CFG.Method, warnings = 0,
            physicsOk = true, effective = true,
            physicsState = "idle" :: PhysicsState,
            failCount = 0, fallback = false,
            stealth = CFG.Stealth, envelope = "",
        } :: DiagStats,
        warnings = {} :: { { msg: string, t: number } },
    }

    function Diag.warn(msg: string)
        table.insert(Diag.warnings, { msg = msg, t = os.clock() })
        while #Diag.warnings > 5 do
            table.remove(Diag.warnings, 1)
        end
        Diag.stats.warnings = #Diag.warnings
    end

    function Diag.clearWarnings()
        table.clear(Diag.warnings)
        Diag.stats.warnings = 0
    end

    function Diag.reset()
        Diag.clearWarnings()
        for i = 1, MAX_SAMPLES do
            Diag.ring[i] = 0
        end
        Diag.head = 0
        Diag.count = 0
        Diag.sum = 0
        Diag.enabled = CFG.Diag
        Diag.stats.enabled = CFG.Diag
        Diag.stats.fps = 0
        Diag.stats.frameMs = 0
        Diag.stats.vel = 0
        Diag.stats.target = CFG.Speed
        Diag.stats.method = CFG.Method
        Diag.stats.physicsOk = true
        Diag.stats.effective = true
        Diag.stats.physicsState = "idle"
        Diag.stats.failCount = 0
        Diag.stats.fallback = false
        Diag.stats.stealth = CFG.Stealth
        Diag.stats.envelope = ""
    end

    function Diag.setEnabled(on: boolean)
        CFG.Diag = on
        Diag.enabled = on
        Diag.stats.enabled = on
        if not on then
            Diag.reset()
        end
    end

    function Diag.sample(dt: number)
        if not Diag.enabled then return end
        local idx = (Diag.head % MAX_SAMPLES) + 1
        if Diag.count < MAX_SAMPLES then
            Diag.count += 1
        else
            Diag.sum -= Diag.ring[idx]
        end
        Diag.ring[idx] = dt
        Diag.sum += dt
        Diag.head = idx
    end

    function Diag.update(v: Vector3, targetSpeed: number, physicsOk: boolean, effective: boolean, pState: PhysicsState, fails: number)
        if not Diag.enabled then return end
        local avg = Diag.sum / math.max(Diag.count, 1)
        Diag.stats.enabled      = true
        Diag.stats.fps          = math.floor(1 / math.max(avg, 0.001))
        Diag.stats.frameMs      = avg * 1000
        Diag.stats.vel          = v.Magnitude
        Diag.stats.target       = targetSpeed
        Diag.stats.method       = CFG.Method
        Diag.stats.physicsOk    = physicsOk
        Diag.stats.effective    = effective
        Diag.stats.physicsState = pState
        Diag.stats.failCount    = fails
        Diag.stats.fallback     = (pState == "fallback")
        Diag.stats.stealth      = CFG.Stealth
    end

    ----------------------------------------------------------------------
    -- MODERN PHYSICS ADAPTERS & ATOMIC 4-STATE FSM
    ----------------------------------------------------------------------
    local function effectiveSpeedCap(): number
        return if CFG.Stealth then math.min(CFG.Speed, CFG.StealthCap) else CFG.Speed
    end

    local function forceLimit(root: BasePart): number
        local mass = math.max(root.AssemblyMass, 0.05)
        local raw  = math.max(1800, effectiveSpeedCap() * CFG.Smooth * 2)
        return mass * math.min(raw, 60000)
    end

    local function makeAttachment(root: BasePart): Attachment
        local att = Instance.new("Attachment")
        att.Name = "AetherFly_Att"
        att.Position = root.CFrame:PointToObjectSpace(root.AssemblyCenterOfMass)
        att.Parent = root
        return att
    end

    local function makeAlignOrientation(root: BasePart, att: Attachment): AlignOrientation
        local ao = Instance.new("AlignOrientation")
        ao.Name = "AetherFly_AO"
        ao.Mode = Enum.OrientationAlignmentMode.OneAttachment
        ao.Attachment0 = att
        ao.Enabled = true
        ao.RigidityEnabled = false
        ao.MaxTorque = math.max(root.AssemblyMass, 0.05) * 3000
        ao.MaxAngularVelocity = 14
        ao.Responsiveness = CFG.Turn
        ao.CFrame = root.CFrame.Rotation
        ao.Parent = root
        return ao
    end

    local function destroyObj(inst: Instance?)
        if inst then pcall(function() inst:Destroy() end) end
    end

    local M1: PhysicsAdapter = {
        name = "VEL",
        needsAttachment = true,
        setup = function(root, att)
            if not att then return nil end
            local lv: LinearVelocity?, ao: AlignOrientation?
            local ok = pcall(function()
                local l = Instance.new("LinearVelocity")
                l.Name = "AetherFly_LV"
                l.Attachment0 = att
                l.Enabled = true
                l.RelativeTo = Enum.ActuatorRelativeTo.World
                l.VelocityConstraintMode = Enum.VelocityConstraintMode.Vector
                pcall(function()
                    l.ForceLimitsEnabled = true
                    l.ForceLimitMode = Enum.ForceLimitMode.Magnitude
                end)
                l.MaxForce = forceLimit(root)
                l.VectorVelocity = Vector3.zero
                l.Parent = root
                lv = l
                ao = makeAlignOrientation(root, att)
            end)
            if not ok or not lv or not ao then
                destroyObj(ao)
                destroyObj(lv)
                return nil
            end
            return { attach = att, lv = lv, ao = ao }
        end,
        apply = function(o, root, v, target, _)
            local lv, ao = o.lv, o.ao
            if not (lv and lv.Parent == root) then return false end
            lv.VectorVelocity = v
            lv.MaxForce = forceLimit(root)
            if o.attach and o.attach.Parent == root then
                o.attach.Position = root.CFrame:PointToObjectSpace(root.AssemblyCenterOfMass)
            end
            if target and ao and ao.Parent == root then
                ao.CFrame = target.Rotation
            end
            return true
        end,
        teardown = function(o)
            destroyObj(o.ao)
            destroyObj(o.lv)
            destroyObj(o.attach)
        end,
    }

    local M2: PhysicsAdapter = {
        name = "FORCE",
        needsAttachment = true,
        setup = function(root, att)
            if not att then return nil end
            local vf: VectorForce?, ao: AlignOrientation?
            local ok = pcall(function()
                local f = Instance.new("VectorForce")
                f.Name = "AetherFly_VF"
                f.Attachment0 = att
                f.Enabled = true
                f.RelativeTo = Enum.ActuatorRelativeTo.World
                f.ApplyAtCenterOfMass = true
                f.Force = Vector3.zero
                f.Parent = root
                vf = f
                ao = makeAlignOrientation(root, att)
            end)
            if not ok or not vf or not ao then
                destroyObj(ao)
                destroyObj(vf)
                return nil
            end
            return { attach = att, vf = vf, ao = ao }
        end,
        apply = function(o, root, v, target, dt)
            local vf, ao = o.vf, o.ao
            if not (vf and vf.Parent == root) then return false end
            local mass = math.max(root.AssemblyMass, 0.05)
            local safeDt = math.max(dt, 1 / 240)
            local gain = expSmooth(14, safeDt) / safeDt

            local maxF = forceLimit(root)
            local gravForce = Vector3.new(0, workspace.Gravity * mass, 0)
            local gUnit, gMag = safeUnit(gravForce)
            if gMag > maxF then
                gravForce = gUnit * maxF
                gMag = maxF
            end

            local avail = math.max(0, maxF - gMag)
            local driveForce = (v - root.AssemblyLinearVelocity) * gain * mass
            local dUnit, dMag = safeUnit(driveForce)
            if dMag > avail then
                driveForce = dUnit * avail
            end

            vf.Force = gravForce + driveForce
            if o.attach and o.attach.Parent == root then
                o.attach.Position = root.CFrame:PointToObjectSpace(root.AssemblyCenterOfMass)
            end
            if target and ao and ao.Parent == root then
                ao.CFrame = target.Rotation
            end
            return true
        end,
        teardown = function(o)
            destroyObj(o.ao)
            destroyObj(o.vf)
            destroyObj(o.attach)
        end,
    }

    local M3_LOOKAHEAD = 0.12
    local M3: PhysicsAdapter = {
        name = "ALIGN",
        needsAttachment = true,
        setup = function(root, att)
            if not att then return nil end
            local ap: AlignPosition?, ao: AlignOrientation?
            local ok = pcall(function()
                local a = Instance.new("AlignPosition")
                a.Name = "AetherFly_AP"
                a.Attachment0 = att
                a.Enabled = true
                a.Mode = Enum.PositionAlignmentMode.OneAttachment
                a.MaxForce = forceLimit(root)
                a.MaxVelocity = math.huge
                a.Responsiveness = clamp(math.max(effectiveSpeedCap() / 1.5, 50), 40, 200)
                a.Position = root.Position
                a.Parent = root
                ap = a
                ao = makeAlignOrientation(root, att)
            end)
            if not ok or not ap or not ao then
                destroyObj(ao)
                destroyObj(ap)
                return nil
            end
            return { attach = att, ap = ap, ao = ao, hoverPos = root.Position }
        end,
        apply = function(o, root, v, target, _)
            local ap, ao = o.ap, o.ao
            if not (ap and ap.Parent == root) then return false end
            ap.MaxForce = forceLimit(root)
            local mag = v.Magnitude
            ap.MaxVelocity = math.max(mag * 1.5, 20)
            ap.Responsiveness = clamp(math.max(effectiveSpeedCap() / 1.5, 50), 40, 200)

            if mag < 0.1 then
                if not o.hoverPos or (root.Position - o.hoverPos).Magnitude > 10 then
                    o.hoverPos = root.Position
                end
                ap.Position = o.hoverPos :: Vector3
            else
                o.hoverPos = nil
                ap.Position = root.Position + v * M3_LOOKAHEAD
            end

            if o.attach and o.attach.Parent == root then
                o.attach.Position = root.CFrame:PointToObjectSpace(root.AssemblyCenterOfMass)
            end
            if target and ao and ao.Parent == root then
                ao.CFrame = target.Rotation
            end
            return true
        end,
        teardown = function(o)
            destroyObj(o.ao)
            destroyObj(o.ap)
            destroyObj(o.attach)
        end,
    }

    local M4: PhysicsAdapter = {
        name = "DIRECT",
        needsAttachment = false,
        setup = function(_, _)
            return {}
        end,
        apply = function(_, root, v, target, dt)
            root.AssemblyLinearVelocity = v + Vector3.new(0, 0.5 * workspace.Gravity * dt, 0)
            root.AssemblyAngularVelocity = Vector3.zero
            if target then
                local alpha = expSmooth(CFG.Turn, dt)
                root.CFrame = CFrame.new(root.Position) * root.CFrame.Rotation:Lerp(target.Rotation, alpha)
            end
            return true
        end,
        teardown = function(_) end,
    }

    local DEFAULT_ADAPTERS: { [number]: PhysicsAdapter } = { [1] = M1, [2] = M2, [3] = M3, [4] = M4 }
    local METHOD_NAMES = table.freeze({ [1] = "VEL", [2] = "FORCE", [3] = "ALIGN", [4] = "DIRECT" })
    local METHOD_FULL = table.freeze({
        [1] = "LinearVelocity (Constraint)",
        [2] = "VectorForce PD (Physics)",
        [3] = "AlignPosition (Constraint)",
        [4] = "Direct Assembly (No Constraint)",
    })

    local MAX_SETUP_RETRIES = 2
    local STALL_FRAME_LIMIT = 30

    local function checkObjHealth(root: BasePart?, method: number, o: PhysicsObj?, adapters: { [number]: PhysicsAdapter }): boolean
        if not o or not root or not root.Parent then return false end
        local adapter = adapters[method]
        if not adapter then return false end
        if method == 4 and adapter == M4 then return true end
        local att = o.attach
        if adapter.needsAttachment ~= false and not (att and att.Parent == root) then
            return false
        end
        if method == 1 then
            local lv, ao = o.lv, o.ao
            return (lv ~= nil and lv.Parent == root and lv.Enabled and lv.Attachment0 == att and lv.MaxForce > 1)
               and (ao ~= nil and ao.Parent == root and ao.Enabled and ao.Attachment0 == att and ao.MaxTorque > 1)
        elseif method == 2 then
            local vf, ao = o.vf, o.ao
            return (vf ~= nil and vf.Parent == root and vf.Enabled and vf.Attachment0 == att)
               and (ao ~= nil and ao.Parent == root and ao.Enabled and ao.Attachment0 == att and ao.MaxTorque > 1)
        elseif method == 3 then
            local ap, ao = o.ap, o.ao
            return (ap ~= nil and ap.Parent == root and ap.Enabled and ap.Attachment0 == att and ap.MaxForce > 1)
               and (ao ~= nil and ao.Parent == root and ao.Enabled and ao.Attachment0 == att and ao.MaxTorque > 1)
        end
        return true
    end

    local PhysicsManager = {}
    PhysicsManager.__index = PhysicsManager

    function PhysicsManager.new(silent: boolean?, customAdapters: { [number]: PhysicsAdapter }?)
        return setmetatable({
            adapters = customAdapters or DEFAULT_ADAPTERS,
            objs = nil :: PhysicsObj?,
            root = nil :: BasePart?,
            method = 0,
            state = "idle" :: PhysicsState,
            failCount = 0,
            stallFrames = 0,
            lastCheckPos = Vector3.zero,
            effective = true,
            setupTime = 0,
            nextRetry = 0,
            silent = silent == true,
            lastTransition = "init->idle",
        }, PhysicsManager)
    end

    function PhysicsManager:emitWarn(msg: string)
        if not self.silent then
            log(msg, true)
            Diag.warn(msg)
        end
    end

    function PhysicsManager:emitNotify(msg: string)
        if not self.silent and notify then
            notify(msg)
        end
    end

    function PhysicsManager:teardownCurrent()
        if self.objs then
            local adapter = self.adapters[self.method]
            if adapter then
                pcall(adapter.teardown, self.objs)
            end
        end
        self.objs = nil
        self.method = 0
        self.stallFrames = 0
    end

    function PhysicsManager:commitState(nextState: PhysicsState, root: BasePart?, method: number, objs: PhysicsObj?)
        local prev = self.state
        self.state = nextState
        self.root = root
        self.method = method
        self.objs = objs
        self.lastTransition = `{prev}->{nextState}`
    end

    function PhysicsManager:clearFailureCounters()
        self.failCount = 0
        self.stallFrames = 0
        self.nextRetry = 0
        self.effective = true
    end

    function PhysicsManager:resetState()
        self:teardownCurrent()
        self:clearFailureCounters()
        self:commitState("idle", nil, 0, nil)
    end

    function PhysicsManager:enterFallback(root: BasePart, reason: string)
        self:teardownCurrent()
        self.effective = true
        self:commitState("fallback", root, 0, nil)
        self:emitWarn(reason)
        self:emitNotify("Physics: DIRECT fallback")
    end

    function PhysicsManager:setup(root: BasePart, method: number): boolean
        local adapter = self.adapters[method]
        if not adapter then
            self:enterFallback(root, `Invalid physics method {method}`)
            return false
        end
        if root.Parent and not self.silent then
            setSpatialFilter(root.Parent)
        end

        local newAtt: Attachment? = nil
        local ok, newObjs = pcall(function()
            local a: Attachment? = if adapter.needsAttachment ~= false then makeAttachment(root) else nil
            newAtt = a
            return adapter.setup(root, a)
        end)

        if not ok or not newObjs or not checkObjHealth(root, method, newObjs, self.adapters) then
            if newObjs then
                pcall(adapter.teardown, newObjs)
            else
                destroyObj(newAtt)
            end
            self:teardownCurrent()
            self.failCount += 1
            if self.failCount >= MAX_SETUP_RETRIES then
                self:enterFallback(root, `Physics setup failed (M{method}) -> fallback`)
            else
                self.nextRetry = os.clock() + 0.5
                self:commitState("retrying", root, 0, nil)
                self:emitWarn(`Physics setup retry ({self.failCount}/{MAX_SETUP_RETRIES})`)
            end
            return false
        end

        self:teardownCurrent()
        self.stallFrames = 0
        self.lastCheckPos = root.Position
        self.effective = true
        self.setupTime = os.clock()
        self:commitState("active", root, method, newObjs)
        return true
    end

    function PhysicsManager:isHealthy(): boolean
        if self.state == "fallback" then return true end
        if self.state ~= "active" then return false end
        return checkObjHealth(self.root, self.method, self.objs, self.adapters)
    end

    function PhysicsManager:verifyEffective(root: BasePart, commandedVel: Vector3)
        if self.state ~= "active" or self.method == 4 then
            self.stallFrames = 0
            self.effective = true
            self.lastCheckPos = root.Position
            return
        end

        local grounded = false
        pcall(function() grounded = root:IsGrounded() end)

        local cmdUnit, cmdMag = safeUnit(commandedVel)
        local disp = (root.Position - self.lastCheckPos).Magnitude
        self.lastCheckPos = root.Position

        if cmdMag > 25 and not grounded and root.AssemblyLinearVelocity.Magnitude < 0.5 and disp < 0.1 then
            if not isPathBlocked(root.Position, cmdUnit, 4) then
                self.stallFrames += 1
                self.effective = (self.stallFrames < 10)
                if self.stallFrames >= STALL_FRAME_LIMIT then
                    self.stallFrames = 0
                    self.failCount += 1
                    if self.failCount >= MAX_SETUP_RETRIES then
                        self:enterFallback(root, `Constraint ineffective (M{self.method}) -> fallback`)
                    else
                        self:emitWarn(`Motion stalled (M{self.method})`)
                        self:setup(root, self.method)
                    end
                end
                return
            end
        end

        self.stallFrames = 0
        self.effective = true
    end

    function PhysicsManager:ensureActive(root: BasePart, method: number)
        if self.state == "fallback" then return end
        if self.state == "active" and self:isHealthy() then
            if os.clock() - self.setupTime > 1.0 and self.stallFrames == 0 then
                self.failCount = 0
            end
            return
        end

        local now = os.clock()
        if self.state == "active" then
            local lived = now - self.setupTime
            self.failCount = if lived < 0.5 then self.failCount + 1 else 1
            self:teardownCurrent()
            if self.failCount >= MAX_SETUP_RETRIES then
                self:enterFallback(root, `Constraint stripped (M{method}) -> fallback`)
                return
            end
            self:commitState("retrying", root, 0, nil)
            self.nextRetry = now + 0.75
            return
        end

        if now < self.nextRetry then return end
        self:setup(root, method)
    end

    function PhysicsManager:apply(root: BasePart, v: Vector3, target: CFrame?, dt: number): boolean
        if self.state == "fallback" then
            M4.apply({}, root, v, target, dt)
            return true
        end
        if self.state ~= "active" or not self.objs or not self.root then return false end
        local adapter = self.adapters[self.method]
        if not adapter then return false end
        local ok, res = pcall(adapter.apply, self.objs, self.root, v, target, dt)
        return ok and res ~= false
    end

    function PhysicsManager:teardown()
        self:teardownCurrent()
        self.effective = true
        self:commitState("idle", nil, 0, nil)
    end

    local physics = PhysicsManager.new(false)

    ENV.__AetherFlyEarlyCleanup = function()
        if destroyed then return end
        destroyObj(gui)
        pcall(function() Scope:clearAll() end)
        pcall(function() physics:teardown() end)
    end

    ----------------------------------------------------------------------
    -- INSTANTIABLE STEALTH CONTROLLER (ISOLATED FOR TESTS & LIVE FLIGHT)
    ----------------------------------------------------------------------
    local StealthController = {}
    StealthController.__index = StealthController

    function StealthController.new(silent: boolean?)
        return setmetatable({
            silent = silent == true,
            active = false,
            saved = nil :: {
                WalkSpeed: number,
                JumpPower: number,
                JumpHeight: number,
                UseJumpPower: boolean,
                AutoRotate: boolean,
                Jump: boolean,
                PlatformStand: boolean,
                states: { [Enum.HumanoidStateType]: boolean },
            }?,
            sample = { t = 0, pos = Vector3.zero, expectedDisp = Vector3.zero, maxDt = 0 },
            rubberCooldown = 0,
            acceptStreak = 0,
            rejectStreak = 0,
            stallConfirm = 0,
            lastAnomalyReason = "none",
            lastRejectWarn = 0,
            envelopeState = "ok",
        }, StealthController)
    end

    function StealthController:enter(hum: Humanoid)
        if self.active then return end
        local root = hum.RootPart or (hum.Parent and hum.Parent:FindFirstChild("HumanoidRootPart") :: BasePart?)
        self.saved = {
            WalkSpeed     = hum.WalkSpeed,
            JumpPower     = hum.JumpPower,
            JumpHeight    = hum.JumpHeight,
            UseJumpPower  = hum.UseJumpPower,
            AutoRotate    = hum.AutoRotate,
            Jump          = hum.Jump,
            PlatformStand = hum.PlatformStand,
            states = {
                [Enum.HumanoidStateType.FallingDown] = hum:GetStateEnabled(Enum.HumanoidStateType.FallingDown),
                [Enum.HumanoidStateType.Ragdoll]     = hum:GetStateEnabled(Enum.HumanoidStateType.Ragdoll),
                [Enum.HumanoidStateType.Climbing]    = hum:GetStateEnabled(Enum.HumanoidStateType.Climbing),
                [Enum.HumanoidStateType.Jumping]     = hum:GetStateEnabled(Enum.HumanoidStateType.Jumping),
            },
        }
        pcall(function()
            hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
            hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
            hum:SetStateEnabled(Enum.HumanoidStateType.Climbing, false)
            hum:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)
        end)
        self.active = true
        self.sample.t = os.clock()
        self.sample.pos = if root then root.Position else Vector3.zero
        self.sample.expectedDisp = Vector3.zero
        self.sample.maxDt = 0
        self.rubberCooldown = 0
        self.acceptStreak = 0
        self.rejectStreak = 0
        self.stallConfirm = 0
        self.lastAnomalyReason = "none"
        self:applyPosture(hum)
    end

    function StealthController:detectDrift(hum: Humanoid)
        if not self.saved then return end
        if hum.WalkSpeed ~= 0 then
            self.saved.WalkSpeed = hum.WalkSpeed
        end
        if hum.AutoRotate ~= false then
            self.saved.AutoRotate = hum.AutoRotate
        end
        if hum.UseJumpPower then
            if hum.JumpPower ~= 0 then
                self.saved.JumpPower = hum.JumpPower
            end
        else
            if hum.JumpHeight ~= 0 then
                self.saved.JumpHeight = hum.JumpHeight
            end
        end
    end

    function StealthController:applyPosture(hum: Humanoid)
        if hum.PlatformStand then hum.PlatformStand = false end
        if hum.WalkSpeed ~= 0 then hum.WalkSpeed = 0 end
        if hum.AutoRotate ~= false then hum.AutoRotate = false end
        if hum.Jump then hum.Jump = false end
        if hum.UseJumpPower then
            if hum.JumpPower ~= 0 then hum.JumpPower = 0 end
        else
            if hum.JumpHeight ~= 0 then hum.JumpHeight = 0 end
        end
        local st = hum:GetState()
        if st == Enum.HumanoidStateType.Freefall or st == Enum.HumanoidStateType.Jumping then
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
        end
    end

    function StealthController:exit(hum: Humanoid)
        if not self.active then return end
        local saved = self.saved
        self.active = false
        self.saved = nil
        self.sample.pos = Vector3.zero
        self.sample.expectedDisp = Vector3.zero
        self.sample.maxDt = 0
        self.stallConfirm = 0
        self.lastAnomalyReason = "none"
        self.envelopeState = "ok"
        if not (hum and hum.Parent and saved) then return end
        pcall(function()
            hum.WalkSpeed = saved.WalkSpeed
            if hum.UseJumpPower then
                hum.JumpPower = saved.JumpPower
            else
                hum.JumpHeight = saved.JumpHeight
            end
            hum.AutoRotate    = saved.AutoRotate
            hum.Jump          = saved.Jump
            hum.PlatformStand = saved.PlatformStand
            for st, was in saved.states do
                hum:SetStateEnabled(st, was)
            end
        end)
    end

    function StealthController:envelope(v: Vector3, root: BasePart): Vector3
        local y = root.Position.Y
        local ceiling, floor = CFG.StealthCeiling, CFG.StealthVoid
        if y > ceiling then
            local over = math.min(1, (y - ceiling) / 50)
            self.envelopeState = "high"
            return v + Vector3.new(0, -40 * over, 0)
        elseif y < floor then
            local under = math.min(1, (floor - y) / 50)
            self.envelopeState = "low"
            return v + Vector3.new(0, 40 * under, 0)
        end
        self.envelopeState = "ok"
        return v
    end

    function StealthController:resetSample(pos: Vector3)
        self.sample.t = os.clock()
        self.sample.pos = pos
        self.sample.expectedDisp = Vector3.zero
        self.sample.maxDt = 0
    end

    function StealthController:trackProgress(root: BasePart, dt: number, sendVel: Vector3)
        local grounded = false
        pcall(function() grounded = root:IsGrounded() end)

        if grounded or self.rubberCooldown > 0 then
            if self.rubberCooldown > 0 then self.rubberCooldown -= dt end
            self.stallConfirm = 0
            self:resetSample(root.Position)
            return
        end

        self.sample.expectedDisp += sendVel * dt
        if dt > self.sample.maxDt then self.sample.maxDt = dt end

        local now = os.clock()
        if now - self.sample.t >= 0.35 then
            if self.sample.maxDt > 0.06 then
                self.stallConfirm = 0
                self:resetSample(root.Position)
                return
            end

            local delta = root.Position - self.sample.pos
            local expDir, expMag = safeUnit(self.sample.expectedDisp)

            if delta.Magnitude > math.max(expMag * 3, 60) then
                self.stallConfirm = 0
                self.lastAnomalyReason = "external_teleport"
                self:resetSample(root.Position)
                return
            end

            if expMag > 7 then
                local projected = delta:Dot(expDir)
                local obstructed = isPathBlocked(root.Position, expDir, 4.5)

                if obstructed then
                    self.stallConfirm = 0
                    self.lastAnomalyReason = "obstructed"
                else
                    local isPushback = projected < -3
                    local isStalled  = expMag > 16 and projected < expMag * 0.12
                    if isStalled then
                        self.stallConfirm += 1
                    else
                        self.stallConfirm = 0
                    end

                    if isPushback or self.stallConfirm >= 2 then
                        self.stallConfirm = 0
                        self.rejectStreak += 1
                        self.acceptStreak = 0
                        self.lastAnomalyReason = if isPushback then "backward_delta" else "low_progress"
                        local old = CFG.StealthCap
                        CFG.StealthCap = math.max(CFG.StealthMin, math.floor(CFG.StealthCap * 0.7))
                        if not self.silent and old - CFG.StealthCap >= 3 then
                            notify(`Cap -> {CFG.StealthCap}`)
                            refreshStealth()
                        end
                        self.rubberCooldown = 1.5
                        if not self.silent then
                            Diag.warn(`Progress anomaly ({self.lastAnomalyReason})`)
                        end
                    elseif projected >= expMag * 0.45 then
                        self.lastAnomalyReason = "none"
                        self.acceptStreak += 1
                        self.rejectStreak = math.max(0, self.rejectStreak - 1)
                        if self.acceptStreak >= 5 and CFG.StealthCap < CFG.StealthMax then
                            CFG.StealthCap = math.min(CFG.StealthMax, CFG.StealthCap + 2)
                            self.acceptStreak = 0
                            if not self.silent then refreshStealth() end
                        end
                    end
                end
            end

            self:resetSample(root.Position)
        end

        if not self.silent and self.rejectStreak >= 3 and now - self.lastRejectWarn > 30 then
            self.lastRejectWarn = now
            notify("Low progress — check stealth")
            self.rejectStreak = 0
        end
    end

    function StealthController:getState()
        if not self.active then return { active = false } end
        return {
            active = true,
            saved = if self.saved then {
                WalkSpeed = self.saved.WalkSpeed,
                JumpPower = self.saved.JumpPower,
                JumpHeight = self.saved.JumpHeight,
                AutoRotate = self.saved.AutoRotate,
                PlatformStand = self.saved.PlatformStand,
                Jump = self.saved.Jump,
            } else nil,
            cap = CFG.StealthCap,
            rejectStreak = self.rejectStreak,
            acceptStreak = self.acceptStreak,
            lastAnomalyReason = self.lastAnomalyReason,
            envelope = self.envelopeState,
        }
    end

    local Stealth = StealthController.new(false)

    ----------------------------------------------------------------------
    -- ORIENTATION
    ----------------------------------------------------------------------
    local function uprightCFrame(root: BasePart): CFrame
        local flat = heading
        if not flat then
            local look = root.CFrame.LookVector
            local candidate = Vector3.new(look.X, 0, look.Z)
            if candidate.Magnitude < 0.05 then
                local cam = workspace.CurrentCamera
                if cam then
                    local l = cam.CFrame.LookVector
                    candidate = Vector3.new(l.X, 0, l.Z)
                end
            end
            local u, m = safeUnit(candidate)
            flat = if m > 0.01 then u else Vector3.new(0, 0, -1)
        end
        return CFrame.lookAlong(root.Position, flat :: Vector3)
    end

    local function aimCFrame(root: BasePart, cam: Camera, dt: number, spdCap: number): CFrame?
        local look = cam.CFrame.LookVector
        local flat, fMag = safeUnit(Vector3.new(look.X, 0, look.Z))
        if fMag < 0.01 then
            flat = heading or Vector3.new(0, 0, -1)
        else
            heading = flat
        end
        local pitch = math.asin(clamp(look.Y, -1, 1)) * CFG.Pitch
        if CFG.Tilt > 0 then
            local lean = clamp(vel:Dot(flat) / math.max(spdCap, 1), -1, 1) * CFG.Tilt
            pitch -= lean
        end
        pitch = clamp(pitch, -CFG.MaxPitch, CFG.MaxPitch)
        local want = 1
        if pitch < 0 then
            local hit = workspace:Raycast(root.Position, Vector3.new(0, -12, 0), rayParams)
            if hit then
                local d = root.Position.Y - hit.Position.Y
                want = clamp((d - 3.5) / 6, 0, 1)
            end
        end
        groundK += (want - groundK) * expSmooth(8, dt)
        if pitch < 0 then pitch *= groundK end
        local dir = flat * math.cos(pitch) + Vector3.new(0, math.sin(pitch), 0)
        return CFrame.lookAlong(root.Position, dir)
    end

    ----------------------------------------------------------------------
    -- INPUT (FULL 3D CAMERA-ALIGNED FLIGHT)
    ----------------------------------------------------------------------
    local function isPress(i: InputObject): boolean
        return i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch
    end

    local function isReleaseState(state: Enum.UserInputState): boolean
        return state == Enum.UserInputState.End or state == Enum.UserInputState.Cancel
    end

    Scope:spawn(function()
        local ok, result = pcall(function()
            local ps = LP:WaitForChild("PlayerScripts", 10)
            local pm = ps and ps:WaitForChild("PlayerModule", 10)
            return if pm and pm:IsA("ModuleScript") then (require(pm) :: any):GetControls() else nil
        end)
        if destroyed then return end
        if ok and result then
            controls = result
        else
            log("PlayerModule unavailable; using MoveDirection", true)
        end
    end)

    local function flatCamCFrame(cam: Camera): CFrame
        local look = cam.CFrame.LookVector
        local flatLook, m = safeUnit(Vector3.new(look.X, 0, look.Z))
        if m < 0.01 then
            local up = cam.CFrame.UpVector
            local sign = if look.Y >= 0 then -1 else 1
            flatLook, m = safeUnit(Vector3.new(up.X * sign, 0, up.Z * sign))
            if m < 0.01 then flatLook = Vector3.new(0, 0, -1) end
        end
        return CFrame.lookAlong(Vector3.zero, flatLook)
    end

    local function getMove(hum: Humanoid, cam: Camera): Vector3
        if controls then
            local ok, v = pcall(controls.GetMoveVector, controls)
            if ok and typeof(v) == "Vector3" then
                local flatV = Vector3.new(v.X, 0, v.Z)
                local fUnit, fMag = safeUnit(flatV)
                if fMag > 0.001 then
                    local inputVec = if fMag > 1 then fUnit else flatV
                    return cam.CFrame:VectorToWorldSpace(inputVec)
                end
            else
                controls = nil
                log("PlayerModule stopped responding", true)
            end
        end

        local md = hum.MoveDirection
        if md.Magnitude > 0.01 then
            local flatMd = Vector3.new(md.X, 0, md.Z)
            if flatMd.Magnitude > 0.01 then
                local localInput = flatCamCFrame(cam):VectorToObjectSpace(flatMd)
                return cam.CFrame:VectorToWorldSpace(localInput)
            end
            return md
        end
        return Vector3.zero
    end

    local function refreshPads()
        local ok, list = pcall(UIS.GetConnectedGamepads, UIS)
        pads = if ok and type(list) == "table" then list else {}
    end
    refreshPads()
    Scope:bind(UIS.GamepadConnected, refreshPads)
    Scope:bind(UIS.GamepadDisconnected, refreshPads)

    local function verticalInput(hum: Humanoid?): number
        local up = uiUp - uiDown
        if not UIS:GetFocusedTextBox() then
            if held[KC.Space] or held[KC.E] then up += 1 end
            if held[KC.LeftControl] or held[KC.Q] then up -= 1 end
        end
        if UIS.TouchEnabled and not CFG.Stealth and hum and hum.Jump then
            up += 1
        end
        for _, pad in pads do
            if UIS:IsGamepadButtonDown(pad, KC.ButtonA)
            or UIS:IsGamepadButtonDown(pad, KC.ButtonR2) then up += 1 end
            if UIS:IsGamepadButtonDown(pad, KC.ButtonB)
            or UIS:IsGamepadButtonDown(pad, KC.ButtonL2) then up -= 1 end
        end
        return clamp(up, -1, 1)
    end

    local function releaseAllInput()
        for _, r in releasers do r() end
        table.clear(held)
        uiUp, uiDown = 0, 0
    end

    ----------------------------------------------------------------------
    -- STATE PROTECTION & CHAR PREP
    ----------------------------------------------------------------------
    local PROTECT_STATES = table.freeze({
        Enum.HumanoidStateType.FallingDown,
        Enum.HumanoidStateType.Ragdoll,
    })

    local function protectStates(hum: Humanoid)
        if protectHum == hum then return end
        if protectHum then restoreStates() end
        local saved: { [Enum.HumanoidStateType]: boolean } = {}
        protectHum = hum
        protectSaved = saved
        for _, st in PROTECT_STATES do
            pcall(function()
                saved[st] = hum:GetStateEnabled(st)
                hum:SetStateEnabled(st, false)
            end)
        end
    end

    restoreStates = function()
        local hum, saved = protectHum, protectSaved
        protectHum, protectSaved = nil, nil
        if not (hum and saved and hum.Parent) then return end
        for st, was in saved do
            pcall(function() hum:SetStateEnabled(st, was) end)
        end
    end

    local function prepareChar(hum: Humanoid, root: BasePart)
        protectStates(hum)
        prevPS = hum.PlatformStand
        hum.Jump = false
        if not CFG.Stealth then hum.PlatformStand = true end
        heading, groundK = nil, 1
        vel = Vector3.zero
        Diag.clearWarnings()
        physics:resetState()
        physics:setup(root, CFG.Method)
    end

    ----------------------------------------------------------------------
    -- FLIGHT STEP
    ----------------------------------------------------------------------
    local flyConn: RBXScriptConnection? = nil
    local settleConn: RBXScriptConnection? = nil

    local function step(dt: number)
        if dt > 0.1 then dt = 0.1 end
        Diag.sample(dt)

        local hum, root = cHum, cRoot
        if not (hum and root and hum.Parent and root.Parent and LP.Character == hum.Parent) then
            local _, h, r = getChar()
            if not (h and r) then
                setFly(false, true)
                notify("Character lost")
                return
            end
            cHum, cRoot = h, r
            prepareChar(h, r)
            hum, root = h, r
        end
        if not hum or not root then return end
        if hum.Health <= 0 then setFly(false, true); return end
        if hum.SeatPart then setFly(false, true); notify("Seated"); return end

        if CFG.Stealth then
            if not Stealth.active then Stealth:enter(hum) end
            Stealth:detectDrift(hum)
            Stealth:applyPosture(hum)
        else
            if Stealth.active then Stealth:exit(hum) end
            if not hum.PlatformStand then hum.PlatformStand = true end
        end

        local cam = workspace.CurrentCamera
        if not cam then return end

        physics:ensureActive(root, CFG.Method)

        local actual = root.AssemblyLinearVelocity
        if vel.Magnitude > 15 and actual.Magnitude < 2 then
            vel = vel:Lerp(actual, 0.5)
        end

        local spdCap = effectiveSpeedCap()
        local dir = getMove(hum, cam) + Vector3.new(0, verticalInput(hum), 0)
        local dUnit, dMag = safeUnit(dir)
        if dMag > 1 then dir = dUnit end
        local rate = if dMag > 0.02 then CFG.Smooth else CFG.Stop
        vel = vel:Lerp(dir * spdCap, expSmooth(rate, dt))

        local sendVel = vel
        if CFG.Stealth then
            local sUnit, sMag = safeUnit(sendVel)
            if sMag > CFG.StealthCap then
                sendVel = sUnit * CFG.StealthCap
            end
            sendVel = Stealth:envelope(sendVel, root)
        end

        local target = aimCFrame(root, cam, dt, spdCap)
        local ok = physics:apply(root, sendVel, target, dt)
        if not ok then
            root.AssemblyLinearVelocity = sendVel + Vector3.new(0, 0.5 * workspace.Gravity * dt, 0)
            root.AssemblyAngularVelocity = Vector3.zero
            if target then
                local alpha = expSmooth(CFG.Turn, dt)
                root.CFrame = CFrame.new(root.Position) * root.CFrame.Rotation:Lerp(target.Rotation, alpha)
            end
        end

        physics:verifyEffective(root, sendVel)

        if CFG.Stealth and Stealth.active then
            Stealth:trackProgress(root, dt, sendVel)
        end

        Diag.stats.envelope = if Stealth.active then Stealth.envelopeState else ""
        Diag.update(sendVel, spdCap, physics:isHealthy(), physics.effective, physics.state, physics.failCount)
    end

    ----------------------------------------------------------------------
    -- RELEASE / SETTLE / SETFLY
    ----------------------------------------------------------------------
    release = function()
        if settleConn then Scope:untrackTransient(settleConn); settleConn = nil end
        if flyConn    then Scope:untrackTransient(flyConn);    flyConn    = nil end
        flying = false
        physics:resetState()
        vel = Vector3.zero

        if Stealth.active and cHum then Stealth:exit(cHum) end
        if not engaged then return end
        engaged = false

        local hum, root = cHum, cRoot
        local seated = hum ~= nil and hum.SeatPart ~= nil
        if root and root.Parent and not seated then
            pcall(function()
                root.AssemblyLinearVelocity = Vector3.zero
                root.AssemblyAngularVelocity = Vector3.zero
                root.CFrame = uprightCFrame(root)
            end)
        end
        if hum and hum.Parent then
            local was = (prevPS == true)
            prevPS = nil
            pcall(function() hum.PlatformStand = was end)
            if hum.Health > 0 and not was and not seated then
                pcall(function() hum:ChangeState(Enum.HumanoidStateType.Freefall) end)
            end
        end
        Scope:delay(1.5, function()
            if not engaged then restoreStates() end
        end)
    end

    local function beginSettle(hum: Humanoid, root: BasePart)
        local t0 = os.clock()
        settleConn = Scope:trackTransient(PHYS_STEP:Connect(function(dt: number)
            if dt > 0.1 then dt = 0.1 end
            if destroyed or not (hum.Parent and root.Parent) or hum.Health <= 0 or hum.SeatPart then
                release()
                return
            end
            vel = vel:Lerp(Vector3.zero, expSmooth(CFG.Brake, dt))
            local target = uprightCFrame(root)
            if not physics:apply(root, vel, target, dt) then
                root.AssemblyLinearVelocity = vel + Vector3.new(0, 0.5 * workspace.Gravity * dt, 0)
                local alpha = expSmooth(CFG.Turn, dt)
                root.CFrame = CFrame.new(root.Position) * root.CFrame.Rotation:Lerp(target.Rotation, alpha)
            end
            local elapsed = os.clock() - t0
            local upright = root.CFrame.UpVector.Y > 0.995
            if elapsed >= 0.9 or (elapsed >= 0.15 and vel.Magnitude < 2 and upright) then
                release()
            end
        end))
    end

    setFly = function(on: boolean, instant: boolean?)
        if destroyed then return end
        if on then
            if flying then return end
            local _, hum, root = getChar()
            if not (hum and root) then notify("No character"); return end
            if hum.Health <= 0 then notify("Dead"); return end
            if hum.SeatPart then notify("Stand up first"); return end

            local resume = (settleConn ~= nil and engaged and cHum == hum and cRoot == root)
            if settleConn then Scope:untrackTransient(settleConn); settleConn = nil end
            if not resume then
                release()
                cHum, cRoot = hum, root
                prepareChar(hum, root)
                engaged = true
            end
            flying = true
            flyConn = Scope:trackTransient(PHYS_STEP:Connect(step))
        else
            if settleConn then
                Scope:untrackTransient(settleConn)
                settleConn = nil
            end
            if not flying then
                if engaged then release() end
                if setUI then setUI() end
                return
            end
            flying = false
            if flyConn then Scope:untrackTransient(flyConn); flyConn = nil end
            local hum, root = cHum, cRoot
            local canSettle = (not instant) and engaged and hum ~= nil and root ~= nil
                and hum.Parent ~= nil and root.Parent ~= nil and hum.Health > 0 and hum.SeatPart == nil
            if canSettle and hum and root then
                beginSettle(hum, root)
            else
                release()
            end
        end
        if setUI then setUI() end
    end

    ----------------------------------------------------------------------
    -- UI BUILDER & REACTIVE THEME ENGINE
    ----------------------------------------------------------------------
    local themeListeners: { (Color3) -> () } = {}
    local function onTheme(fn: (Color3) -> ())
        themeListeners[#themeListeners + 1] = fn
        fn(accent)
    end
    local function applyTheme(idx: number)
        CFG.Theme = clamp(math.floor(idx), 1, #THEMES)
        accent = THEMES[CFG.Theme].color
        for _, fn in themeListeners do
            pcall(fn, accent)
        end
    end

    local function new(class: string, props: { [string]: any }, parent: Instance?): any
        local o = Instance.new(class)
        if o:IsA("GuiBase2d") then
            pcall(function() (o :: any).AutoLocalize = false end)
        end
        for k, v in props do
            (o :: any)[k] = v
        end
        if parent then
            o.Parent = parent
        end
        return o
    end

    local function tween(o: Instance, props: { [string]: any }, t: number?, style: Enum.EasingStyle?)
        TweenService:Create(
            o,
            TweenInfo.new(t or 0.16, style or Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
            props
        ):Play()
    end

    local function round(o: Instance, r: number): UICorner
        return new("UICorner", { CornerRadius = UDim.new(0, r) }, o)
    end

    gui = new("ScreenGui", {
        Name = "AetherFly_v5",
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        DisplayOrder = 999,
    })
    pcall(function()
        gui.ScreenInsets = Enum.ScreenInsets.DeviceSafeInsets
        gui.SafeAreaCompatibility = Enum.SafeAreaCompatibility.None
        gui.ClipToDeviceSafeArea = false
    end)

    local function mount(): boolean
        local gethuiFn = ENV.gethui
        local candidates: { () -> Instance? } = {
            function()
                return if typeof(gethuiFn) == "function" then gethuiFn() else nil
            end,
            function() return game:GetService("CoreGui") end,
            function() return LP:FindFirstChildOfClass("PlayerGui") or LP:WaitForChild("PlayerGui", 5) end,
        }
        for _, get in candidates do
            local ok, parent = pcall(get)
            if ok and typeof(parent) == "Instance" then
                local ok2 = pcall(function() gui.Parent = parent end)
                if ok2 and gui.Parent == parent then return true end
            end
        end
        return false
    end
    if not mount() then error("no UI parent available") end

    Scope:bind(gui.AncestryChanged, function(_, parent: Instance?)
        if not parent and not destroyed then
            log("UI removed externally, shutting down")
            destroy()
        end
    end)

    local function viewport(): Vector2
        local a = gui.AbsoluteSize
        if a.X > 10 and a.Y > 10 then return a end
        local cam = workspace.CurrentCamera
        local v = cam and cam.ViewportSize
        if v and v.X > 10 and v.Y > 10 then return v end
        return Vector2.new(1280, 720)
    end

    local function computeScale(): number
        local vp = viewport()
        return clamp(math.min((vp.Y - 16) / H_FULL, (vp.X - 16) / W, 1), 0.55, 1)
    end

    local function clampPos(x: number, y: number, isCollapsed: boolean?, customVp: Vector2?, customScale: number?): (number, number)
        local vp = customVp or viewport()
        local s = customScale or (if uiScale then uiScale.Scale else 1)
        local col = if isCollapsed ~= nil then isCollapsed else collapsed
        local scaledW = W * s
        local scaledH = (if col then H_MIN else H_FULL) * s
        return clamp(x, 0, math.max(0, vp.X - scaledW)),
               clamp(y, 0, math.max(0, vp.Y - scaledH))
    end

    main = new("Frame", {
        Size = UDim2.fromOffset(W, if collapsed then H_MIN else H_FULL),
        BackgroundColor3 = C.Bg,
        BorderSizePixel = 0,
        ClipsDescendants = true,
        Active = true,
    }, gui)
    round(main, 14)
    local mainStroke: UIStroke = new("UIStroke", { Color = C.White, Transparency = 0.88, Thickness = 1 }, main)
    uiScale = new("UIScale", { Scale = computeScale() }, main)

    if not (isFinite(posX) and isFinite(posY)) then
        local vp, s = viewport(), uiScale.Scale
        if UIS.TouchEnabled and not UIS.KeyboardEnabled then
            posX, posY = vp.X - W * s - 12, 12
        else
            posX, posY = 24, (vp.Y - H_FULL * s) / 2
        end
    end
    posX, posY = clampPos(posX :: number, posY :: number)
    main.Position = UDim2.fromOffset(posX :: number, posY :: number)

    local bar: Frame = new("Frame", {
        Size = UDim2.new(1, 0, 0, H_MIN),
        BackgroundTransparency = 1,
        Active = true,
    }, main)

    local titleLabel: TextLabel = new("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(14, 0),
        Size = UDim2.new(1, -90, 1, 0),
        Text = "AetherFly v5.6",
        FontFace = FONT_BOLD,
        TextSize = 13,
        TextColor3 = C.Text,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, bar)

    local titleToken = 0
    notify = function(msg: string)
        if destroyed then return end
        titleToken += 1
        local my = titleToken
        titleLabel.Text = msg
        titleLabel.TextColor3 = C.Off
        Scope:delay(3, function()
            if my == titleToken then
                titleLabel.Text = "AetherFly v5.6"
                titleLabel.TextColor3 = C.Text
            end
        end)
    end

    local titleBtnInput: InputObject? = nil
    local dragInput: InputObject? = nil
    local dragMove: RBXScriptConnection? = nil
    local dragEnd: RBXScriptConnection? = nil

    local function stopDrag()
        dragInput = nil
        if dragMove then Scope:untrackTransient(dragMove); dragMove = nil end
        if dragEnd  then Scope:untrackTransient(dragEnd);  dragEnd  = nil end
    end

    local function iconBtn(txt: string, xOff: number): TextButton
        local b: TextButton = new("TextButton", {
            Size = UDim2.fromOffset(28, 28),
            Position = UDim2.new(1, xOff, 0.5, -14),
            BackgroundColor3 = C.Card,
            Text = txt,
            FontFace = FONT_BOLD,
            TextSize = 14,
            TextColor3 = C.Dim,
            AutoButtonColor = false,
            Selectable = false,
        }, bar)
        round(b, 8)
        Scope:bind(b.MouseEnter, function() tween(b, { TextColor3 = C.Text }) end)
        Scope:bind(b.MouseLeave, function() tween(b, { TextColor3 = C.Dim }) end)
        Scope:bind(b.InputBegan, function(i: InputObject)
            if isPress(i) then
                titleBtnInput = i
                if dragInput == i then stopDrag() end
                local c: RBXScriptConnection
                c = Scope:trackTransient(i.Changed:Connect(function()
                    if isReleaseState(i.UserInputState) then
                        Scope:untrackTransient(c)
                        if titleBtnInput == i then titleBtnInput = nil end
                    end
                end))
            end
        end)
        return b
    end
    local btnMin   = iconBtn(if collapsed then "+" else "-", -68)
    local btnClose = iconBtn("x", -36)

    local body: Frame = new("Frame", {
        Position = UDim2.fromOffset(0, H_MIN),
        Size = UDim2.new(1, 0, 1, -H_MIN),
        BackgroundTransparency = 1,
        Visible = not collapsed,
    }, main)
    new("UIPadding", {
        PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12),
        PaddingTop  = UDim.new(0, 2),  PaddingBottom = UDim.new(0, 2),
    }, body)

    local function trackPress(obj: GuiObject, onDown: () -> (), onUp: () -> ())
        local active: InputObject? = nil
        local function releasePress()
            if active then
                active = nil
                onUp()
            end
        end
        Scope:bind(obj.InputBegan, function(i: InputObject)
            if not isPress(i) or active then return end
            active = i
            onDown()
            local c: RBXScriptConnection
            c = Scope:trackTransient(i.Changed:Connect(function()
                if isReleaseState(i.UserInputState) then
                    Scope:untrackTransient(c)
                    if active == i then releasePress() end
                end
            end))
        end)
        Scope:bind(obj.MouseLeave, function()
            if active and active.UserInputType == Enum.UserInputType.MouseButton1 then
                releasePress()
            end
        end)
        releasers[#releasers + 1] = releasePress
    end

    -- Toggle Button (Y = 2..46)
    local toggle: TextButton = new("TextButton", {
        Size = UDim2.new(1, 0, 0, 44),
        Position = UDim2.fromOffset(0, 2),
        BackgroundColor3 = C.Card,
        AutoButtonColor = false,
        Text = "",
        BorderSizePixel = 0,
        Selectable = false,
    }, body)
    round(toggle, 12)
    local tStroke: UIStroke = new("UIStroke", { Color = C.Off, Transparency = 0.45, Thickness = 1.5 }, toggle)
    local dot: Frame = new("Frame", {
        Size = UDim2.fromOffset(10, 10),
        Position = UDim2.new(0, 16, 0.5, -5),
        BackgroundColor3 = C.Off,
        BorderSizePixel = 0,
    }, toggle)
    round(dot, 5)
    local tLabel: TextLabel = new("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(36, 0),
        Size = UDim2.new(1, -46, 1, 0),
        Text = "FLY  OFF",
        FontFace = FONT_BOLD,
        TextSize = 14,
        TextColor3 = C.Text,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, toggle)

    -- Speed Control (Y = 50..94)
    local speedRow: Frame = new("Frame", {
        Position = UDim2.fromOffset(0, 50),
        Size = UDim2.new(1, 0, 0, 44),
        BackgroundColor3 = C.Card,
        BorderSizePixel = 0,
    }, body)
    round(speedRow, 12)
    local speedBox: TextBox = new("TextBox", {
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(44, 2),
        Size = UDim2.new(1, -88, 0, 30),
        Text = "SPEED  60",
        FontFace = FONT_MED,
        TextSize = 13,
        TextColor3 = C.Dim,
        ClearTextOnFocus = true,
        TextEditable = true,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, speedRow)
    local track: Frame = new("Frame", {
        Position = UDim2.new(0, 48, 0, 35),
        Size = UDim2.new(1, -96, 0, 3),
        BackgroundColor3 = C.Track,
        BorderSizePixel = 0,
    }, speedRow)
    round(track, 2)
    local fill: Frame = new("Frame", {
        Size = UDim2.new(0.3, 0, 1, 0),
        BorderSizePixel = 0,
    }, track)
    round(fill, 2)
    onTheme(function(col) fill.BackgroundColor3 = col end)

    refreshSpeed = function()
        if not speedBox:IsFocused() then
            speedBox.Text = `SPEED  {CFG.Speed}`
        end
        fill.Size = UDim2.new(CFG.Speed / (CFG.Speed + 100), 0, 1, 0)
    end

    local function setSpeed(v: number)
        if not isFinite(v) then return end
        local n = clamp(math.floor(v + 0.5), CFG.Min, CFG.Cap)
        if n == CFG.Speed then return end
        CFG.Speed = n
        refreshSpeed()
        saveDebounced()
    end

    local function stepFor(speed: number): number
        return math.max(CFG.Step, math.floor(speed * 0.05))
    end

    Scope:bind(speedBox.Focused, function() speedBox.TextColor3 = C.Text end)
    Scope:bind(speedBox.FocusLost, function()
        speedBox.TextColor3 = C.Dim
        local digits = string.gsub(speedBox.Text, "[^%d%.]", "")
        local n = tonumber(digits)
        if n then setSpeed(n) end
        refreshSpeed()
    end)

    local function stepBtn(txt: string, pos: UDim2, sign: number)
        local b: TextButton = new("TextButton", {
            Size = UDim2.fromOffset(44, 44),
            Position = pos,
            BackgroundTransparency = 1,
            Text = txt,
            FontFace = FONT_BOLD,
            TextSize = 20,
            TextColor3 = accent,
            AutoButtonColor = false,
            Selectable = false,
        }, speedRow)
        onTheme(function(col) b.TextColor3 = col end)
        local holdThread: thread? = nil
        trackPress(b, function()
            if holdThread then Scope:cancelThread(holdThread); holdThread = nil end
            setSpeed(CFG.Speed + sign * stepFor(CFG.Speed))
            holdThread = Scope:spawn(function()
                task.wait(0.35)
                while not destroyed do
                    setSpeed(CFG.Speed + sign * stepFor(CFG.Speed))
                    task.wait(0.06)
                end
            end)
        end, function()
            if holdThread then
                Scope:cancelThread(holdThread)
                holdThread = nil
            end
        end)
    end
    stepBtn("-", UDim2.fromOffset(0, 0), -1)
    stepBtn("+", UDim2.new(1, -44, 0, 0), 1)

    -- Vertical Hold Buttons (Y = 98..134)
    local function holdBtn(txt: string, isRight: boolean, onChange: (number) -> ())
        local b: TextButton = new("TextButton", {
            Position = if isRight then UDim2.new(0.5, 3, 0, 98) else UDim2.fromOffset(0, 98),
            Size = UDim2.new(0.5, -3, 0, 36),
            BackgroundColor3 = C.Card,
            Text = txt,
            FontFace = FONT_BOLD,
            TextSize = 12,
            TextColor3 = C.Dim,
            AutoButtonColor = false,
            Selectable = false,
        }, body)
        round(b, 10)
        trackPress(b, function()
            onChange(1)
            tween(b, { TextColor3 = accent, BackgroundColor3 = C.CardHi }, 0.1)
        end, function()
            onChange(0)
            tween(b, { TextColor3 = C.Dim, BackgroundColor3 = C.Card }, 0.1)
        end)
    end
    holdBtn("UP",   false, function(v) uiUp = v end)
    holdBtn("DOWN", true,  function(v) uiDown = v end)

    -- Chips Grid (Y = 138, 168, 198)
    local function chip(text: string, isRight: boolean, parent: Instance): TextButton
        local b: TextButton = new("TextButton", {
            Position = if isRight then UDim2.new(0.5, 2, 0, 0) else UDim2.fromOffset(0, 0),
            Size = UDim2.new(0.5, -2, 0, 26),
            BackgroundColor3 = C.Card,
            Text = text,
            FontFace = FONT_BOLD,
            TextSize = 10,
            TextColor3 = C.Dim,
            AutoButtonColor = false,
            Selectable = false,
        }, parent)
        round(b, 8)
        return b
    end

    local chipsRow1 = new("Frame", { Position = UDim2.fromOffset(0, 138), Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1 }, body)
    local modeChip    = chip("MODE: VEL",   false, chipsRow1)
    local stealthChip = chip("STEALTH OFF", true,  chipsRow1)

    local chipsRow2 = new("Frame", { Position = UDim2.fromOffset(0, 168), Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1 }, body)
    local keyChip   = chip("KEY  F",      false, chipsRow2)
    local themeChip = chip("THEME: CYAN", true,  chipsRow2)

    local chipsRow3 = new("Frame", { Position = UDim2.fromOffset(0, 198), Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1 }, body)
    local diagChip  = chip("DIAG  OFF", false, chipsRow3)
    local resetChip = chip("RESET",     true,  chipsRow3)

    -- Telemetry Bar (Y = 228..250)
    local diagBar: Frame = new("Frame", {
        Position = UDim2.fromOffset(0, 228),
        Size = UDim2.new(1, 0, 0, 22),
        BackgroundColor3 = C.Card,
        BorderSizePixel = 0,
        Visible = CFG.Diag,
    }, body)
    round(diagBar, 6)
    local diagLabel: TextLabel = new("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(8, 0),
        Size = UDim2.new(1, -16, 1, 0),
        Text = "waiting...",
        FontFace = FONT_MONO,
        TextSize = 11,
        TextColor3 = C.Dim,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, diagBar)

    -- Logo Footer (Y = 254..284)
    local logo = new("Frame", {
        Position = UDim2.fromOffset(0, 254),
        Size = UDim2.new(1, 0, 0, 30),
        BackgroundTransparency = 1,
    }, body)
    local row = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(0, 24),
        AutomaticSize = Enum.AutomaticSize.X,
        BackgroundTransparency = 1,
    }, logo)
    new("UIListLayout", {
        FillDirection = Enum.FillDirection.Horizontal,
        HorizontalAlignment = Enum.HorizontalAlignment.Center,
        VerticalAlignment = Enum.VerticalAlignment.Center,
        SortOrder = Enum.SortOrder.LayoutOrder,
        Padding = UDim.new(0, 7),
    }, row)

    local function logoLine(order: number, fadeIn: boolean)
        local l = new("Frame", {
            LayoutOrder = order,
            Size = UDim2.fromOffset(28, 1),
            BackgroundColor3 = C.White,
            BorderSizePixel = 0,
        }, row)
        local g: UIGradient = new("UIGradient", {
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, if fadeIn then 1 else 0.1),
                NumberSequenceKeypoint.new(1, if fadeIn then 0.1 else 1),
            }),
        }, l)
        onTheme(function(col) g.Color = ColorSequence.new(col) end)
    end
    local function logoDiamond(order: number)
        local d: Frame = new("Frame", {
            LayoutOrder = order,
            Size = UDim2.fromOffset(6, 6),
            Rotation = 45,
            BorderSizePixel = 0,
            BackgroundColor3 = accent,
        }, row)
        onTheme(function(col) d.BackgroundColor3 = col end)
    end
    logoLine(1, true)
    logoDiamond(2)
    new("TextLabel", {
        LayoutOrder = 3,
        BackgroundTransparency = 1,
        Size = UDim2.fromOffset(0, 24),
        AutomaticSize = Enum.AutomaticSize.X,
        Text = "By",
        FontFace = FONT_MED,
        TextSize = 11,
        TextColor3 = C.Dim,
    }, row)
    local codeR: TextLabel = new("TextLabel", {
        LayoutOrder = 4,
        BackgroundTransparency = 1,
        Size = UDim2.fromOffset(0, 24),
        AutomaticSize = Enum.AutomaticSize.X,
        Text = "codeR",
        FontFace = FONT_BLACK,
        TextSize = 17,
        TextColor3 = C.White,
    }, row)
    local glow: UIStroke     = new("UIStroke",   { Thickness = 1, Transparency = 0.6, Color = accent }, codeR)
    local shine: UIGradient  = new("UIGradient", { Offset = Vector2.new(-1, 0) }, codeR)
    onTheme(function(col)
        glow.Color = col
        shine.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, col),
            ColorSequenceKeypoint.new(0.42, col),
            ColorSequenceKeypoint.new(0.5, C.White),
            ColorSequenceKeypoint.new(0.58, col),
            ColorSequenceKeypoint.new(1, col),
        })
    end)
    logoDiamond(5)
    logoLine(6, false)

    shimmer = TweenService:Create(
        shine,
        TweenInfo.new(1.6, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut),
        { Offset = Vector2.new(1, 0) }
    )
    local function playShimmer()
        if destroyed or collapsed or not main.Visible then return end
        shine.Offset = Vector2.new(-1, 0)
        shimmer:Play()
    end

    ----------------------------------------------------------------------
    -- UI REFRESHERS
    ----------------------------------------------------------------------
    setUI = function()
        local col = if flying then accent else C.Off
        tween(dot, { BackgroundColor3 = col })
        tween(tStroke, { Color = col })
        tLabel.Text = if flying then "FLY  ON" else "FLY  OFF"
        mainStroke.Color = if flying then accent else C.White
        mainStroke.Transparency = if flying then 0.65 else 0.88
    end

    onTheme(function()
        if flying then setUI() end
        if CFG.Stealth and refreshStealth then refreshStealth() end
        if CFG.Diag and refreshDiag then refreshDiag() end
    end)

    refreshMethod = function()
        modeChip.Text = `MODE: {METHOD_NAMES[CFG.Method]}`
        modeChip.TextColor3 = if CFG.Method == 4 then C.Warn else C.Text
    end

    refreshStealth = function()
        if CFG.Stealth then
            stealthChip.Text = `STEALTH {math.floor(CFG.StealthCap)}`
            stealthChip.TextColor3 = accent
        else
            stealthChip.Text = "STEALTH OFF"
            stealthChip.TextColor3 = C.Dim
        end
    end

    refreshKey = function()
        keyChip.Text = `KEY  {string.upper(string.sub(CFG.Key.Name, 1, 8))}`
    end

    refreshTheme = function()
        themeChip.Text = `THEME: {THEMES[CFG.Theme].name}`
        themeChip.TextColor3 = accent
    end

    refreshDiag = function()
        diagChip.Text = if CFG.Diag then "DIAG  ON" else "DIAG  OFF"
        diagChip.TextColor3 = if CFG.Diag then accent else C.Dim
        diagBar.Visible = CFG.Diag
    end

    local diagAccum = 0
    Scope:bind(RunService.PreRender, function(dt: number)
        if not CFG.Diag or destroyed then return end
        diagAccum += dt
        if diagAccum < 0.25 then return end
        diagAccum = 0
        local s = Diag.stats
        local physTag = if s.fallback then " FB"
            elseif not s.physicsOk then " !PHYS"
            elseif not s.effective then " !STALL"
            else ""
        diagLabel.Text = string.format(
            "%3dfps | %4.0f/%4.0f v | %.1fms | %s%s%s%s",
            s.fps, s.vel, s.target, s.frameMs,
            METHOD_NAMES[s.method] or "?",
            physTag,
            if s.warnings > 0 then ` !{s.warnings}` else "",
            if s.stealth and s.envelope ~= "ok" and s.envelope ~= "" then ` ↑{s.envelope}` else ""
        )
    end)

    refreshSpeed()
    setUI()
    refreshMethod()
    refreshStealth()
    refreshKey()
    refreshTheme()
    refreshDiag()

    ----------------------------------------------------------------------
    -- UI WIRING
    ----------------------------------------------------------------------
    Scope:bind(toggle.Activated, function() setFly(not flying) end)
    Scope:bind(toggle.MouseEnter, function() tween(toggle, { BackgroundColor3 = C.CardHi }) end)
    Scope:bind(toggle.MouseLeave, function() tween(toggle, { BackgroundColor3 = C.Card }) end)

    Scope:bind(modeChip.Activated, function()
        CFG.Method = (CFG.Method % 4) + 1
        refreshMethod()
        saveDebounced()
        Diag.clearWarnings()
        physics:clearFailureCounters()
        notify(METHOD_FULL[CFG.Method])
        if (flying or settleConn ~= nil) and cRoot then
            physics:setup(cRoot, CFG.Method)
        else
            physics:resetState()
        end
    end)

    Scope:bind(stealthChip.Activated, function()
        CFG.Stealth = not CFG.Stealth
        refreshStealth()
        saveDebounced()
        if CFG.Stealth then
            notify(`Stealth ON (cap {math.floor(CFG.StealthCap)})`)
        else
            notify("Stealth OFF")
            if Stealth.active and cHum then Stealth:exit(cHum) end
        end
    end)

    Scope:bind(themeChip.Activated, function()
        local nextTheme = (CFG.Theme % #THEMES) + 1
        applyTheme(nextTheme)
        refreshTheme()
        saveDebounced()
        playShimmer()
    end)

    Scope:bind(diagChip.Activated, function()
        Diag.setEnabled(not CFG.Diag)
        refreshDiag()
        saveDebounced()
        notify(if CFG.Diag then "Diag ON" else "Diag OFF")
    end)

    Scope:bind(resetChip.Activated, function()
        CFG.Speed      = DEFAULTS.Speed
        CFG.Theme      = DEFAULTS.Theme
        CFG.Key        = DEFAULTS.Key
        CFG.Stealth    = DEFAULTS.Stealth
        CFG.StealthCap = DEFAULTS.StealthCap
        CFG.Method     = DEFAULTS.Method

        applyTheme(CFG.Theme)
        Diag.setEnabled(DEFAULTS.Diag)
        Diag.reset()
        physics:clearFailureCounters()
        if Stealth.active and cHum then Stealth:exit(cHum) end
        if (flying or settleConn ~= nil) and cRoot then
            physics:setup(cRoot, CFG.Method)
        else
            physics:resetState()
        end

        refreshSpeed()
        refreshMethod()
        refreshStealth()
        refreshKey()
        refreshTheme()
        refreshDiag()
        setUI()

        local vp, s = viewport(), uiScale.Scale
        local isMobile = UIS.TouchEnabled and not UIS.KeyboardEnabled
        local nx, ny = clampPos(
            if isMobile then vp.X - W * s - 12 else 24,
            if isMobile then 12 else (vp.Y - H_FULL * s) / 2
        )
        posX, posY = nx, ny
        tween(main, { Position = UDim2.fromOffset(nx, ny) }, 0.2)

        if futureSchemaLocked then
            notify("Reset (newer save preserved)")
        else
            writeNow()
            notify("Settings reset")
        end
    end)

    local listening, listenToken = false, 0
    local function stopListening()
        listening = false
        listenToken += 1
        refreshKey()
        tween(keyChip, { TextColor3 = C.Dim })
    end

    Scope:bind(keyChip.Activated, function()
        if listening then stopListening(); return end
        listening = true
        listenToken += 1
        local my = listenToken
        keyChip.Text = "PRESS KEY"
        tween(keyChip, { TextColor3 = accent })
        Scope:delay(5, function()
            if listening and listenToken == my then stopListening() end
        end)
    end)

    Scope:bind(UIS.InputBegan, function(i: InputObject, gp: boolean)
        if i.UserInputType == Enum.UserInputType.Keyboard then
            local k = i.KeyCode
            held[k] = true
            if UIS:GetFocusedTextBox() then return end
            if listening then
                if k == KC.Escape then
                    stopListening()
                elseif RESERVED[k] then
                    notify("Key reserved")
                else
                    CFG.Key = k
                    stopListening()
                    saveDebounced()
                end
                return
            end
            if k == CFG.Key then
                setFly(not flying)
            elseif k == KC.Equals or k == KC.KeypadPlus then
                setSpeed(CFG.Speed + stepFor(CFG.Speed))
            elseif k == KC.Minus or k == KC.KeypadMinus then
                setSpeed(CFG.Speed - stepFor(CFG.Speed))
            elseif k == KC.RightShift and not gp then
                main.Visible = not main.Visible
                playShimmer()
            end
        elseif i.KeyCode == KC.ButtonY then
            if UIS:GetFocusedTextBox() then return end
            setFly(not flying)
        end
    end)

    Scope:bind(UIS.InputEnded, function(i: InputObject)
        if i.UserInputType == Enum.UserInputType.Keyboard then
            held[i.KeyCode] = nil
        end
    end)

    ----------------------------------------------------------------------
    -- LAYOUT / COLLAPSE / DRAG
    ----------------------------------------------------------------------
    local function relayout()
        uiScale.Scale = computeScale()
        local nx, ny = clampPos(posX or 24, posY or 24)
        posX, posY = nx, ny
        main.Position = UDim2.fromOffset(nx, ny)
    end
    Scope:bind(gui:GetPropertyChangedSignal("AbsoluteSize"), relayout)

    local collapseToken = 0
    local function setCollapsed(v: boolean)
        collapsed = v
        btnMin.Text = if v then "+" else "-"
        collapseToken += 1
        local my = collapseToken
        if v then
            releaseAllInput()
        else
            body.Visible = true
        end
        local nx, ny = clampPos(posX or 24, posY or 24, v)
        posX, posY = nx, ny
        tween(main, {
            Size = UDim2.fromOffset(W, if v then H_MIN else H_FULL),
            Position = UDim2.fromOffset(nx, ny),
        }, 0.22)
        if v then
            Scope:delay(0.25, function()
                if collapseToken == my and collapsed then body.Visible = false end
            end)
        else
            playShimmer()
        end
        saveDebounced()
    end
    Scope:bind(btnMin.Activated, function() setCollapsed(not collapsed) end)

    Scope:bind(UIS.WindowFocusReleased, function()
        releaseAllInput()
        titleBtnInput = nil
        stopDrag()
    end)

    Scope:bind(bar.InputBegan, function(i: InputObject)
        if not isPress(i) or dragMove or titleBtnInput == i then return end
        local startX, startY = posX or 24, posY or 24
        local mx, my = i.Position.X, i.Position.Y
        local dragging = false
        dragInput = i
        dragMove = Scope:trackTransient(UIS.InputChanged:Connect(function(m: InputObject)
            if titleBtnInput == i then stopDrag(); return end
            if m.UserInputType == Enum.UserInputType.MouseMovement or m == i then
                local dx, dy = m.Position.X - mx, m.Position.Y - my
                if not dragging then
                    if math.abs(dx) + math.abs(dy) < 4 then return end
                    dragging = true
                end
                local nx, ny = clampPos(startX + dx, startY + dy)
                posX, posY = nx, ny
                main.Position = UDim2.fromOffset(nx, ny)
            end
        end))
        dragEnd = Scope:trackTransient(i.Changed:Connect(function()
            if isReleaseState(i.UserInputState) then
                stopDrag()
                if dragging then saveDebounced() end
            end
        end))
    end)

    ----------------------------------------------------------------------
    -- CHARACTER LIFECYCLE
    ----------------------------------------------------------------------
    local function onChar(ch: Model)
        Scope:clearChar()
        release()
        Diag.reset()
        setSpatialFilter(ch)
        cHum, cRoot = nil, nil
        uiUp, uiDown = 0, 0
        setUI()

        local hum  = ch:WaitForChild("Humanoid", 10)
        local root = ch:WaitForChild("HumanoidRootPart", 10)
        if destroyed or LP.Character ~= ch then return end
        if not (hum and hum:IsA("Humanoid") and root and root:IsA("BasePart")) then
            log("character missing Humanoid/HumanoidRootPart", true)
            notify("Unsupported rig")
            return
        end
        cHum, cRoot = hum, root
        Scope:bindChar(hum.Died, function() setFly(false, true) end)
    end

    Scope:bind(LP.CharacterAdded, function(ch: Model)
        Scope:clearChar()
        Scope:spawnChar(onChar, ch)
    end)
    Scope:bind(LP.CharacterRemoving, function() setFly(false, true) end)
    if LP.Character then Scope:spawnChar(onChar, LP.Character) end

    ----------------------------------------------------------------------
    -- PUBLIC API HELPERS
    ----------------------------------------------------------------------
    local function unwrapApiArgs(a: any, b: any, c: any): (any, any)
        if a == ENV.AetherFly then
            return b, c
        end
        return a, b
    end

    ----------------------------------------------------------------------
    -- ISOLATED SELF-TEST SUITE (ZERO LIVE SIDE EFFECTS)
    ----------------------------------------------------------------------
    local function runSelfTests(): { passed: number, failed: number, results: { SelfTestResult } }
        local results: { SelfTestResult } = {}
        local passed, failed = 0, 0
        local function check(name: string, cond: boolean, detail: string)
            if cond then passed += 1 else failed += 1 end
            results[#results + 1] = { name = name, passed = cond, detail = detail }
        end

        local dummy = Instance.new("Part")
        dummy.Size = Vector3.new(2, 2, 1)

        -- 1. Physics FSM transitions with real adapters
        local pm = PhysicsManager.new(true)
        check("FSM initial idle", pm.state == "idle", pm.state)

        local ok1 = pm:setup(dummy, 1)
        check("FSM idle->active (M1)", ok1 and pm.state == "active" and pm:isHealthy(), pm.lastTransition)

        local ok2 = pm:setup(dummy, 2)
        check("FSM active->active atomic swap (M2)", ok2 and pm.state == "active" and pm.lastTransition == "active->active", pm.lastTransition)

        local ok3 = pm:setup(dummy, 3)
        check("FSM active->active atomic swap (M3)", ok3 and pm.state == "active" and pm.lastTransition == "active->active", pm.lastTransition)

        local ok4 = pm:setup(dummy, 4)
        check("FSM active->active zero-instance M4", ok4 and pm.state == "active" and #dummy:GetChildren() == 0, `children={#dummy:GetChildren()}`)

        -- 2. Tamper detection & active->retrying
        pm:setup(dummy, 1)
        if pm.objs and pm.objs.lv then pm.objs.lv.Enabled = false end
        check("Health detects Enabled=false", not pm:isHealthy(), tostring(pm:isHealthy()))

        pm.setupTime = os.clock()
        pm:ensureActive(dummy, 1)
        check("FSM active->retrying on strip", pm.state == "retrying" and pm.failCount == 1, pm.lastTransition)

        -- 3. Mock failing adapter: idle->retrying->fallback->idle
        local failingMock: { [number]: PhysicsAdapter } = {
            [1] = {
                name = "MOCK_FAIL",
                needsAttachment = true,
                setup = function(_, _) return nil end,
                apply = function(_, _, _, _, _) return false end,
                teardown = function(_) end,
            },
        }
        local pmFail = PhysicsManager.new(true, failingMock)
        pmFail:setup(dummy, 1)
        check("FSM mock idle->retrying (attempt 1)", pmFail.state == "retrying" and pmFail.failCount == 1, pmFail.lastTransition)
        pmFail.nextRetry = 0
        pmFail:ensureActive(dummy, 1)
        check("FSM mock retrying->fallback (attempt 2)", pmFail.state == "fallback" and pmFail.failCount == 2, pmFail.lastTransition)

        pmFail:resetState()
        check("FSM fallback->idle on resetState", pmFail.state == "idle" and pmFail.root == nil and pmFail.failCount == 0, pmFail.lastTransition)

        -- 4. Isolated StealthController test (never touches live Stealth state)
        local testStealth = StealthController.new(true)
        local testHum = Instance.new("Humanoid")
        testStealth:enter(testHum)
        testHum.WalkSpeed = 32
        testHum.JumpPower = 64
        testStealth:detectDrift(testHum)
        testStealth:applyPosture(testHum)
        local capturedDrift = (testStealth.saved ~= nil and testStealth.saved.WalkSpeed == 32 and testStealth.saved.JumpPower == 64)
        local jumpSuppressed = (testHum.JumpPower == 0 and not testHum:GetStateEnabled(Enum.HumanoidStateType.Jumping))
        testStealth:exit(testHum)
        check("Isolated Stealth suppresses & restores Jump/Speed", capturedDrift and jumpSuppressed and testHum.WalkSpeed == 32 and testHum.JumpPower == 64, `ws={testHum.WalkSpeed},jp={testHum.JumpPower}`)
        testHum:Destroy()

        -- 5. UI clampPos bounds test
        local shortVp = Vector2.new(800, 360)
        local _, cyExpanded = clampPos(500, 350, false, shortVp, 1.0)
        check("UI clampPos keeps expanded panel in 360px height", cyExpanded == 30, `y={cyExpanded}`)
        local _, cyCollapsed = clampPos(500, 350, true, shortVp, 1.0)
        check("UI clampPos allows collapsed bar down to 322px", cyCollapsed == 322, `y={cyCollapsed}`)

        -- 6. API immutability, dual dot/colon support & sync coroutine safety
        local snap = ENV.AetherFly:getStats()
        snap.fps = 99999
        check("API getStats returns isolated copy", Diag.stats.fps ~= 99999, `internal={Diag.stats.fps}`)

        local c1, c2 = unwrapApiArgs(ENV.AetherFly, false, true)
        local d1, d2 = unwrapApiArgs(false, true, nil)
        check("API supports both colon and dot calls", c1 == false and c2 == true and d1 == false and d2 == true, `c=({tostring(c1)},{tostring(c2)})`)

        local ranSync = false
        local th = Scope:spawn(function() ranSync = true end)
        check("Scope:spawn handles sync completion safely", ranSync and (th == nil or Scope.threads[th] == nil), "ok")

        dummy:Destroy()
        if cRoot and cRoot.Parent then setSpatialFilter(cRoot.Parent) end

        return { passed = passed, failed = failed, results = results }
    end

    ----------------------------------------------------------------------
    -- DESTROY
    ----------------------------------------------------------------------
    destroy = function()
        if destroyed then return end

        pcall(setFly, false, true)
        if settleConn then Scope:untrackTransient(settleConn); settleConn = nil end
        if flyConn    then Scope:untrackTransient(flyConn);    flyConn    = nil end

        pcall(restoreStates)
        if Stealth.active and cHum then
            local h = cHum
            pcall(function() Stealth:exit(h) end)
        end

        pcall(releaseAllInput)
        pcall(writeNow)

        if shimmer then pcall(function() shimmer:Cancel() end) end
        pcall(stopDrag)

        destroyed = true
        TaskEpoch += 1

        Scope:clearAll()
        physics:teardown()
        Diag.reset()
        destroyObj(gui)

        if ENV.__AetherFlyDestroy == destroy then ENV.__AetherFlyDestroy = nil end
        if ENV.AetherFly then ENV.AetherFly = nil end
        ENV.__AetherFlyEarlyCleanup = nil
    end
    ENV.__AetherFlyDestroy = destroy

    ----------------------------------------------------------------------
    -- PUBLIC API (COLON & DOT COMPATIBLE)
    ----------------------------------------------------------------------
    ENV.AetherFly = {
        version = VERSION,
        destroy = function(_self: any)
            destroy()
        end,
        toggle = function(_self: any)
            if destroyed then return end
            setFly(not flying)
        end,
        setFlying = function(a: any, b: any, c: any)
            if destroyed then return end
            local on, instant = unwrapApiArgs(a, b, c)
            setFly(not not on, if instant ~= nil then not not instant else nil)
        end,
        setSpeed = function(a: any, b: any)
            if destroyed then return end
            local n = unwrapApiArgs(a, b, nil)
            local num = tonumber(n)
            if num and isFinite(num) then setSpeed(num) end
        end,
        setMethod = function(a: any, b: any)
            if destroyed then return end
            local n = unwrapApiArgs(a, b, nil)
            local m = clamp(math.floor(tonumber(n) or 1), 1, 4)
            CFG.Method = m
            refreshMethod()
            saveDebounced()
            Diag.clearWarnings()
            physics:clearFailureCounters()
            if (flying or settleConn ~= nil) and cRoot then
                physics:setup(cRoot, m)
            else
                physics:resetState()
            end
        end,
        setStealth = function(a: any, b: any)
            if destroyed then return end
            local on = unwrapApiArgs(a, b, nil)
            CFG.Stealth = not not on
            refreshStealth()
            saveDebounced()
            if not CFG.Stealth and Stealth.active and cHum then Stealth:exit(cHum) end
        end,
        setTheme = function(a: any, b: any)
            if destroyed then return end
            local n = unwrapApiArgs(a, b, nil)
            applyTheme(tonumber(n) or 1)
            refreshTheme()
            saveDebounced()
        end,
        clearDiagnostics = function(_self: any)
            if destroyed then return end
            Diag.reset()
        end,
        getStats = function(_self: any): DiagStats
            return table.clone(Diag.stats)
        end,
        getStealthState = function(_self: any)
            return Stealth:getState()
        end,
        getConfig = function(_self: any)
            return table.clone(CFG)
        end,
        runSelfTests = function(_self: any)
            if destroyed then return { passed = 0, failed = 1, results = {} } end
            return runSelfTests()
        end,
    }

    Scope:bind(btnClose.Activated, destroy)
    playShimmer()
    log(`loaded v{VERSION}`, true)
end

local ok, err = xpcall(boot, function(e) return debug.traceback(tostring(e), 2) end)
if not ok then
    warn(`{TAG} startup failed:\n{tostring(err)}`)
    if ENV.__AetherFlyEarlyCleanup then pcall(ENV.__AetherFlyEarlyCleanup) end
    if ENV.__AetherFlyDestroy then pcall(ENV.__AetherFlyDestroy) end
end
