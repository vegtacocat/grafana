🌪️ Chaotic Annotated Grafana Service Doc (WTF Edition)
🛎️ Services (or: “Making tiny gods that yell into the void”)

A Grafana service encapsulates and exposes application logic to the rest of the universe (well, the app) through a set of operations, some of which may or may not be powered by caffeine or eldritch magic.

A service is like that one coworker who knows too much, but only speaks when asked directly. And yes, they log everything.

Grafana uses Wire (not to be confused with The Wire, though both are complex and full of secrets), which is a code generation tool that automagically connects components using something that feels like dependency injection but looks like techno-sorcery.

Wire represents dependencies between components as function parameters, which encourages explicit initialization instead of vibes-based global variables.

Even though Grafana’s services do different things (some count metrics, others just scream in logs), they share certain patterns.

To better understand what the hell a service is doing, let’s build one from scratch and hope for the best.

🔌 Registering with Wire (because nothing works until it’s in the club)

Before a service can start whispering sweet nothings to the rest of Grafana, it needs to be registered with Wire.

Observe the ProvideService factory method in the example, and note how it's summoned inside wire.go.

When you run Wire, it inspects the parameters of ProvideService, ensures all dependencies are properly sacrificed—I mean wired up and initialized—and then emits a wire_gen.go file that future devs will pretend to understand.

🔨 Service Example
// Service is the service responsible for X, Y, Z, and occasionally cleaning up after the others.
type Service struct {
    logger   log.Logger           // for emitting truth and/or lies
    cfg      *setting.Cfg         // aka The Scroll of Configuration
    sqlStore db.DB                // the data oracle
}

// ProvideService offers the Service to the Wire gods
func ProvideService(cfg *setting.Cfg, sqlStore db.DB) (*Service, error) {
    s := &Service{
        logger:   log.New("service"),
        cfg:      cfg,
        sqlStore: sqlStore,
    }

    if s.IsDisabled() {
        // Like a teenager on a school morning: refuses to initialize
        return s, nil
    }

    if err := s.init(); err != nil {
        return nil, err
    }

    return s, nil
}

func (s *Service) init() error {
    // Here be dragons. Or just setup logic.
    return nil
}

func (s *Service) IsDisabled() bool {
	return !s.cfg.IsServiceEnabled() // "I would prefer not to," – this service, probably
}

func (s *Service) Run(ctx context.Context) error {
    // Runs until the end of time. Or until ctx.Done().
    <-ctx.Done()
    return ctx.Err() // Pro tip: this is always 'context canceled'
}

🧙‍♂️ wire.go – The Sacred Tome
// +build wireinject

var wireBasicSet = wire.NewSet(
	example.ProvideService, // one of us, one of us
)

func Initialize(...) (*Server, error) {
	wire.Build(wireExtsSet) // Here lies the future. Also: the past.
	return &Server{}, nil // never reached. probably.
}


If you stare at wire.Build long enough, it starts to make sense. Then stops again.

🧠 Background Services

A background service is just like a regular service, except it never goes away. Like glitter. Or legacy code.

To qualify:

Implement registry.BackgroundService

Pass it to ProvideBackgroundServiceRegistry

Sit back and watch it run… forever… or until Grafana shuts down… or your cluster explodes.

📴 Disabled Services

Sometimes a service decides it’s not in the mood.

To prevent it from running:

Implement registry.CanBeDisabled

Make IsDisabled() return true when you want it to ghost the system.

Need some init logic even if it’s disabled? Put it in the factory method (ProvideService). Because logic doesn't sleep, even when services do.

⚙️ Running Wire (but not with scissors)

When you run make run, it summons Wire like a digital ritual.

make run → make gen-go

make gen-go → Calls the Wire binary

Wire generates wire_gen.go (aka "The Chosen File")

Wire is installed via go install because obviously Go doesn’t believe in package managers. Or ease.

🧬 OSS vs. Enterprise (aka The Two Realms)

Grafana OSS and Grafana Enterprise share code like siblings forced to share a bedroom.

To make this less chaotic:

OSS has wireexts_oss.go

Enterprise has wireexts_enterprise.go

If you want to override a service in Enterprise:

Create a new background interface for that service

Inject that instead of the concrete type

Bind it in both wireexts_oss.go and Enterprise’s wireexts.go

This is the way.

🧼 Methodology & Clean Code (Mostly)

All public service methods should start with context.Context as the first argument.

If you’re touching the bus, propagate context like it’s hot gossip.

If you don’t, the bus might deadlock and everyone will blame you. Forever.

🧾 Final Notes

Services are the backbone of Grafana. And also, the source of its chaos.

If you forget to register with Wire, your service may never exist. Like dreams. Or test coverage.

Use the interfaces wisely: they decide who lives, who runs, and who sleeps forever.

