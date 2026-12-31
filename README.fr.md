<p align="center"><img src="assets/picohex.svg" alt="PicoHex" width="120"></p>

# PicoBench

[English](README.md) | [简体中文](README.zh.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Português](README.pt.md) | [繁體中文](README.zh-tw.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md)

![CI](https://github.com/PicoHex/PicoBench/actions/workflows/ci.yml/badge.svg)
[![NuGet](https://img.shields.io/nuget/v/PicoBench.svg)](https://www.nuget.org/packages/PicoBench)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Une bibliothèque de benchmarking légère pour .NET avec **deux API complémentaires** : une API impérative et une API basée sur des attributs, générée à partir du code source, entièrement **compatible AOT**. La seule référence NuGet est un polyfill BCL (`System.Threading.Tasks.Extensions`) pour `ValueTask<T>` sur netstandard2.0.

## Caractéristiques

- **Aucune dépendance tierce** — uniquement un polyfill BCL (`System.Threading.Tasks.Extensions`) pour `ValueTask<T>` sur netstandard2.0. Aucun package externe.
- **Deux API** - Impérative (`Benchmark.Run`) pour les tests ad hoc ; basée sur les attributs (`[Benchmark]` + générateur de source) pour les suites structurées
- **Générateur de Source Compatible AOT** - Le générateur incrémental émet des appels de méthode directs sans réflexion à l'exécution
- **Multiplateforme** - Support complet pour Windows, Linux et macOS
- **Chronométrage Sub-Microseconde** - Chronométrages par opération basés sur `Stopwatch`, avec le coût par opération du harness mesuré et déduit. Une charge de travail en dessous de la limite de résolution du run est rapportée comme une borne supérieure (`<limit`) et signalée `ResolutionLimited` — jamais comme un nombre précis à la nanoseconde
- **Limites Déclarées** - `OverheadNs`, `ResolutionLimitNanoseconds`, `ResolutionLimited` et `Unmeasured` disent ce qu'un run a pu résoudre et ce qu'il n'a pas pu résoudre, afin qu'un résultat au niveau du bruit ne puisse pas être lu comme une opération rapide
- **Suivi GC** - Surveille les comptes de collection Gen0/Gen1/Gen2 pendant les benchmarks (setup/teardown exclus)
- **Comptage de Cycles CPU** - Cycles mesurés à l'échelle du thread sur le chemin synchrone (`QueryThreadCycleTime` sous Windows ; `perf_event` sous Linux lorsque l'OS autorise l'accès non privilégié). Les benchmarks asynchrones lisent un compteur à l'échelle du processus, car un compteur par thread ne peut pas être suivi lors des changements de thread, et sont signalés `CpuCyclesAreApproximate` (`~` dans les quatre formats). macOS n'a pas de compteur de cycles : `mach_absolute_time` est un proxy *temporel* monotone, pas des cycles, et il est signalé de la même manière
- **Analyse Statistique** - `Avg`, `P50`, `P90`, `P95`, `P99`, `Min`, `Max`, `StdDev`, `StandardError` et écart-type relatif (`RSD`). Les percentiles utilisent une interpolation linéaire entre les deux échantillons voisins (la méthode dite *type 7* — `PERCENTILE.INC` d'Excel, valeur par défaut de NumPy) et la variance est la variance d'échantillon (`N-1`) ; en dessous d'une vingtaine d'échantillons, P99 est proche du maximum, donc les colonnes de queue ne décrivent pas une queue stable.
- **Formats de Sortie Multiples** - Quatre formateurs intégrés (`IFormatter`) (Console, Markdown, HTML, CSV) plus une sortie de résumé programmatique
- **Benchmarks Paramétrés** - Attribut `[Params]` avec itération automatique du produit cartésien
- **Support de Comparaison** - Base et candidat mesurés en rounds entrelacés ; le verdict est la médiane des ratios appariés par round et exige à la fois une bande morte de 5% et un intervalle sans hypothèse de distribution qui exclut la parité, afin que le bruit d'un round à l'autre ne soit pas publié comme une amélioration
- **Configurable** - Préconfigurations Quick, Default et Precise, auto-calibrage ou configuration entièrement personnalisée
- **netstandard2.0** - Compatible avec .NET Framework **4.7.2+** (`RuntimeInformation` est utilisé inconditionnellement, donc les versions antérieures de .NET Framework ne sont pas prises en charge), .NET Core 2.0+, .NET 5+. Les cibles d'exécution et les exigences de compilation ne sont pas la même chose : cette ligne est une affirmation **d'exécution**. Compiler contre PicoBench — ou l'héberger — exige le **SDK .NET 11 ou plus récent** (`net11.0`).

## Installation

Référencez le package NuGet **PicoBench**. Le générateur de source (`PicoBench.Generators`) est inclus automatiquement comme un analyseur - aucune référence supplémentaire n'est nécessaire.

```bash
dotnet add package PicoBench
```

### Prérequis

- **SDK de compilation / hôte** — le **SDK .NET 11 ou plus récent** (`net11.0`). Tous les projets de ce dépôt ciblent uniquement `net11.0`, donc un SDK antérieur ne peut pas les compiler. Le générateur de source embarqué (`PicoBench.Generators`) est compilé contre **Roslyn 5.12+**, que tout compilateur à partir du SDK 11 charge tel quel ; un compilateur en dessous de ce seuil ignore l'analyseur avec un avertissement `CS9057`, et les points d'entrée générés manquent alors.
- **Cibles d'exécution** — le package cible `netstandard2.0`, donc l'assembly compilé s'exécute sur .NET Framework 4.7.2+, .NET Core 2.0+ et .NET 5+. C'est une affirmation **d'exécution**, pas de compilation : ces consommateurs s'appuient eux aussi sur le même seuil **SDK 11 ou plus récent**.

## Démarrage Rapide

### API Impérative

```csharp
using PicoBench;

var result = Benchmark.Run("My Benchmark", () =>
{
    Thread.SpinWait(100);
});

Console.WriteLine($"Average: {result.Statistics.Avg:F1} ns/op");
```

### API Basée sur les Attributs (Générée par Source)

```csharp
using PicoBench;

var suite = BenchmarkRunner.Run<MyBenchmarks>();
Console.WriteLine(new PicoBench.Formatters.ConsoleFormatter().Format(suite));

[BenchmarkClass]
public partial class MyBenchmarks
{
    [Benchmark(Baseline = true)]
    public void Baseline() { /* ... */ }

    [Benchmark]
    public void Candidate() { /* ... */ }
}
```

> La classe **doit** être `partial`. Le générateur de source émet une implémentation `IBenchmarkClass` au moment de la compilation - sans réflexion, entièrement sûr pour AOT.

> Une utilisation invalide des attributs produit désormais des diagnostics du générateur pour les erreurs courantes comme les classes non `partial`, les baselines dupliquées, les signatures de cycle de vie invalides et les valeurs `[Params]` incompatibles. Le générateur rejette aussi les benchmarks `async void` (PBGEN011) et les classes de benchmark génériques, imbriquées, record ou non instanciables (PBGEN012-015), et avertit pour les `[Params]` vides (PBGEN016) et les attributs de benchmark sur les types de base (PBGEN017).

---

## Référence de l'API Impérative

### Benchmark Basique

```csharp
using PicoBench;
using PicoBench.Formatters;

var result = Benchmark.Run("SpinWait", () => Thread.SpinWait(100));
Console.WriteLine(new ConsoleFormatter().Format(result));
```

### Benchmark avec État (Éviter les Clôtures)

```csharp
var data = new byte[1024];
var result = Benchmark.Run("ArrayCopy", data, static d =>
{
    var copy = new byte[d.Length];
    Buffer.BlockCopy(d, 0, copy, 0, d.Length);
});
```

### Benchmarks avec Portée (DI-Friendly)

```csharp
var result = Benchmark.RunScoped("DbQuery",
    () => new MyDbContext(),
    static ctx => ctx.Users.FirstOrDefault()
);
// Une nouvelle portée est créée par échantillon ; la portée est supprimée après chaque échantillon.
```

Une variante asynchrone est également disponible :

```csharp
var result = await Benchmark.RunScopedAsync("DbQueryAsync",
    () => new MyDbContext(),
    static async ctx => await ctx.Users.FirstOrDefaultAsync()
);
// Variante asynchrone : une nouvelle portée par échantillon, supprimée après chaque échantillon.
```

### Comparer Deux Implémentations

```csharp
var comparison = Benchmark.Compare(
    "String vs StringBuilder",
    "String Concat",  () => { var s = ""; for (int i = 0; i < 100; i++) s += "a"; },
    "StringBuilder",  () => { var sb = new StringBuilder(); for (int i = 0; i < 100; i++) sb.Append('a'); _ = sb.ToString(); }
);

Console.WriteLine($"Speedup: {comparison.Speedup:F2}x ({comparison.ImprovementPercent:F1}%) [{(comparison.Interval?.ToString() ?? "no interval")}] -> {comparison.Outcome}");
```

`Benchmark.Compare(name, baselineAction, candidateAction)` n'exécute **pas** chaque voie une seule fois. Il entrelace les deux voies sur 10 rounds (la voie qui passe en premier alterne à chaque round, afin qu'aucun côté n'hérite d'un processus plus chaud) et rapporte la **médiane des ratios appariés par round**. Ce que cela signifie pour les nombres :

- **`Speedup`** — temps de la base ÷ temps du candidat ; `> 1` signifie que le candidat est plus rapide. Un round dont le candidat n'a rien mesuré ne contribue aucun ratio ; lorsqu'aucun round ne fournit de ratio utilisable, la comparaison rapporte `NaN` (et `ImprovementPercent` vaut `NaN` avec lui) au lieu d'inventer un verdict. Un `ComparisonResult` construit à partir de deux `BenchmarkResult` indépendants rapporte toujours le ratio des deux moyennes. Un round à 0/0 est exactement ce cas : `NaN`, pas `1.0` (une comparaison construite à partir de deux résultats indépendants à zéro conserve le `1.0` historique).
- **`Interval`** — intervalle à 95% sans hypothèse de distribution de cette médiane (2e/9e statistique d'ordre des 10 ratios appariés). `Interval.Contains(1.0)` signifie que la parité reste plausible. Une comparaison construite à partir de deux résultats indépendants n'a **aucun intervalle** (`Interval` vaut `null`) — il n'y a pas de rounds entrelacés à apparier, donc rien ne peut être dit de la dispersion.
- **`Outcome`** — le verdict. `Faster` / `Slower` exigent que le ratio quitte une **bande morte de 5%** *et* (quand un intervalle existe) que l'intervalle exclue 1. Tout ce qui est à l'intérieur est `Inconclusive` ; un ratio qui n'a pas pu être calculé (non fini ou non positif) est `Unknown`, et il en va de même pour une comparaison avec moins de six rounds appariés utilisables (en dessous, l'intervalle ne peut pas couvrir la médiane avec 95% de confiance).
- **`IsFaster`** — `true` uniquement pour `Outcome == Faster`, c'est-à-dire **plus étroit qu'auparavant** : une différence de 3% retourne désormais `false` (`Inconclusive`), et une comparaison sans rounds doit franchir la même bande morte de 5%. Utilisez `Outcome` pour la réponse à trois valeurs et `IsFasterKnown` pour distinguer « aucune différence mesurable » de « impossible de mesurer du tout ».

Coût : une comparaison directe exécute chaque voie 10 fois, soit **20 `Run`s** — réduisez `SampleCount` / `WarmupIterations` pour les runs A/B si c'est trop lent.

### Avancé : Échauffement, Configuration et Nettoyage Séparés

```csharp
var result = Benchmark.Run(
    name:     "Custom",
    action:   () => DoWork(),
    warmup:   () => DoWork(),      // null pour ignorer l'échauffement
    config:   BenchmarkConfig.Precise,
    setup:    () => PrepareState(), // appelé avant chaque échantillon (non chronométré)
    teardown: () => CleanUp()       // appelé après chaque échantillon (non chronométré)
);
```

---

## Référence de l'API Basée sur les Attributs

Décorer une classe **partial** avec `[BenchmarkClass]` et ses méthodes/propriétés avec les attributs ci-dessous. Le générateur de source émet tout le code de connexion au moment de la compilation.

### Attributs

| Attribut | Cible | Description |
|-----------|--------|-------------|
| `[BenchmarkClass]` | Classe | Marque la classe pour la génération de code. Propriété optionnelle `Description`. |
| `[Benchmark]` | Méthode | Marque une méthode sans paramètres comme benchmark. Définir `Baseline = true` pour la méthode de référence. `Description` optionnelle. |
| `[Params(values)]` | Propriété / Champ | Itère les valeurs constantes à la compilation données. Plusieurs propriétés `[Params]` produisent un produit cartésien. |
| `[GlobalSetup]` | Méthode | Appelé **une fois** par combinaison de paramètres, avant l'exécution des benchmarks. |
| `[GlobalCleanup]` | Méthode | Appelé **une fois** par combinaison de paramètres, après l'exécution des benchmarks. |
| `[IterationSetup]` | Méthode | Appelé avant **chaque échantillon** (non chronométré). |
| `[IterationCleanup]` | Méthode | Appelé après **chaque échantillon** (non chronométré). |

Les méthodes `[Benchmark]` et de cycle de vie doivent être des méthodes d'instance, non génériques et sans paramètres. Elles peuvent retourner `void`, `Task`, `ValueTask`, `Task<T>` ou `ValueTask<T>` ; les méthodes asynchrones sont attendues (await) et les valeurs de retour ignorées. Les méthodes `[Benchmark]` ne peuvent pas être `async void` (PBGEN011). Les cibles `[Params]` doivent être des propriétés d'instance modifiables ou des champs d'instance non `readonly`. Les classes de benchmark doivent être non génériques, non imbriquées, non abstraites et déclarer un constructeur public sans paramètre.

### Exemple Complet

```csharp
using PicoBench;

[BenchmarkClass(Description = "Comparaison des stratégies de concaténation de chaînes")]
public partial class StringBenchmarks
{
    [Params(10, 100, 1000)]
    public int N { get; set; }

    [GlobalSetup]
    public void Setup() { /* préparer les données pour N courant */ }

    [GlobalCleanup]
    public void Cleanup() { /* libérer les ressources */ }

    [IterationSetup]
    public void BeforeSample() { /* préparation par échantillon */ }

    [Benchmark(Baseline = true)]
    public void StringConcat()
    {
        var s = string.Empty;
        for (var i = 0; i < N; i++) s += "a";
    }

    [Benchmark]
    public void StringBuilder()
    {
        var sb = new System.Text.StringBuilder();
        for (var i = 0; i < N; i++) sb.Append('a');
        _ = sb.ToString();
    }
}
```

### Exécution

```csharp
// Créer l'instance en interne :
var suite = BenchmarkRunner.Run<StringBenchmarks>(BenchmarkConfig.Quick);

// Ou avec une instance préconfigurée :
var instance = new StringBenchmarks();
var suite2 = BenchmarkRunner.Run(instance, BenchmarkConfig.Quick);
```

## Benchmarks Asynchrones

Les deux APIs prennent en charge le travail asynchrone. Les méthodes de benchmark asynchrones sont attendues (await) à chaque itération ; les méthodes de cycle de vie peuvent mélanger synchrone et asynchrone dans la même classe.

```csharp
// Impérative
var result = await Benchmark.RunAsync("Http call", async () =>
{
    using var response = await httpClient.GetAsync(url);
});

// setup/teardown asynchrone par échantillon
var result2 = await Benchmark.RunAsync(
    "With lifecycle",
    action: async () => await DoWorkAsync(),
    warmup: async () => await DoWorkAsync(),
    config: BenchmarkConfig.Quick,
    setup: async () => await ResetStateAsync(),
    teardown: async () => await DisposeStateAsync());

// Avec état asynchrone (aucune allocation de fermeture ; pas de surcharge setup/teardown)
var result3 = await Benchmark.RunAsync("Stateful", state, async s => await ProcessAsync(s));

// Portées asynchrones (compatible DI)
var result4 = await Benchmark.RunScopedAsync("Scoped",
    () => container.CreateScope(),
    async scope => await scope.Service.DoWorkAsync());
```

Les classes basées sur des attributs peuvent déclarer des benchmarks asynchrones et des méthodes de cycle de vie asynchrones :

```csharp
[BenchmarkClass]
public partial class IoBenchmarks
{
    private string _path = "";

    [GlobalSetup]
    public async Task SetupAsync() => await File.WriteAllTextAsync(_path, "data");

    [IterationSetup]
    public async Task ResetAsync() => await Task.Yield();

    [Benchmark(Baseline = true)]
    public async Task ReadAsync() => await File.ReadAllTextAsync(_path);

    [Benchmark]
    public void ReadSync() => File.ReadAllText(_path);
}
```

- **Modes de mesure** – `AsyncTimingMode.WallClock` (par défaut) mesure la durée totale, suspensions await comprises ; `AsyncTimingMode.CpuOnly` mesure `Process.TotalProcessorTime` et exclut l'attente d'E/S. L'horloge CPU n'avance que par tics du minuteur (généralement 10–16 ms) ; l'auto-calibration relève donc son budget minimal d'échantillon à la granularité mesurée de l'horloge. Le mode CpuOnly ne collecte pas de données GC.
- **Attribution du GC** – les compteurs GC asynchrones sont marqués approximatifs (`GcInfo.IsApproximate`). Les allocations de setup/teardown sont exclues dans les deux modes. Les **octets** alloués sont eux aussi publiés (`GcInfo.AllocatedBytes`) : le chemin synchrone lit le `GC.GetAllocatedBytesForCurrentThread` exact du thread, le chemin asynchrone lit le `GC.GetTotalAllocatedBytes` à l'échelle du processus et est marqué `AllocatedBytesAreApproximate` (affiché `~`), et sur une exécution qui n'expose ni l'un ni l'autre la cellule vaut `N/A` — jamais `0`.
- **Échantillons non mesurables** – en mode `CpuOnly`, une charge de travail plus courte qu'un tick du minuteur de l'OS se lit exactement comme zéro temps CPU. Un tel échantillon est compté dans `Statistics.UnmeasuredSampleCount` (`Unmeasured` vaut `true`), sa valeur par opération devient **un quantum de mesure — une borne supérieure — et non `0.000`**, et les formateurs impriment les cellules par opération comme `N/A`. Les statistiques d'un tel run ne sont pas des mesures du travail : lisez-les comme « en dessous de la résolution de l'horloge CPU ». Les nombres d'itérations ne sont **pas** gonflés en silence pour masquer le problème — seul `AutoCalibrateIterations = true` (les préconfigurations `Quick`/`Precise`) calibre ; `Default` utilise `IterationsPerSample` tel que configuré.
- **Cycles CPU** – le chemin synchrone lit un compteur à l'échelle du thread (`QueryThreadCycleTime` sous Windows, un `perf_event` ouvert pour le thread de mesure sous Linux). Les benchmarks asynchrones lisent un compteur à l'échelle du processus, car un compteur par thread ne peut pas être suivi lors des changements de thread : ce nombre inclut le travail effectué par d'autres threads et est signalé par `Statistics.CpuCyclesAreApproximate`, rendu avec un `~` en Console, Markdown, HTML et CSV. macOS n'a pas de compteur de cycles — `mach_absolute_time` est un proxy *temporel* monotone plutôt que des cycles architecturaux, et il est signalé de la même manière.
- **Annulation** – `BenchmarkConfig.CancellationToken` n'est vérifié qu'aux frontières d'échantillon des benchmarks asynchrones ; les benchmarks synchrones l'ignorent.
- **Classes mixtes** – une méthode `[Benchmark]` synchrone conserve le chemin de mesure synchrone direct même si la classe contient d'autres membres asynchrones.
- **Warmup** – les itérations de warmup n'appellent que le délégué de warmup ; `setup`/`teardown` et `[IterationSetup]`/`[IterationCleanup]` ne s'exécutent pas pendant le warmup. Les actions de warmup doivent être autonomes.

---

## Fidélité de Mesure

PicoBench s'exécute dans le processus ; les réglages du CLR influencent donc les valeurs absolues :

- Désactivez le JIT par niveaux : `DOTNET_TieredCompilation=0`, `DOTNET_TieredPGO=0` (ou `COMPlus_*`).
- Pour les micro-benchmarks mono-thread, utilisez le GC station de travail : `DOTNET_gcServer=0`.
- Les comptes de cycles CPU ne sont disponibles que là où l'OS autorise les compteurs non privilégiés (`QueryThreadCycleTime` sous Windows ; Linux `perf_event` lorsque `perf_event_paranoid` vaut 2 ou moins). Les runs synchrones Windows sont à l'échelle du thread ; les runs asynchrones et macOS utilisent un compteur à l'échelle du processus ou, sous macOS, un proxy d'horloge monotone au lieu de vrais cycles — les deux sont signalés `CpuCyclesAreApproximate`. `EnvironmentInfo` et chaque formateur rapportent quelle source a été utilisée.
- `BenchmarkConfig.BoostPriorities` (par défaut `true`) élève la priorité du processus et du thread uniquement pendant l'exécution, puis restaure les valeurs précédentes.

### Ce que les nombres peuvent et ne peuvent pas résoudre

Chaque run mesure le coût que le harness ajoute lui-même par opération, avec le même nombre d'itérations, le déduit, puis publie la plus petite valeur qu'il peut encore résoudre :

| Champ | Signification |
|---|---|
| `Statistics.OverheadNs` | coût du harness lui-même (dispatch des délégués, gestion de la boucle, lectures d'horloge et de compteur) qui a été mesuré et déduit, publié comme un **total par échantillon** et non comme une valeur par opération : c'est ce que coûte un échantillon avant toute attribution à une seule itération, donc divisez-le par `IterationsPerSample` pour le lire en ns/op (un plancher de 47.8 ns/op sur un run de 1 000 itérations est publié ici comme `47 800` ; les formateurs font cette division avant d'afficher `ns/op`). Le chemin synchrone comme le chemin asynchrone le mesurent, le publient et le déduisent dans cette unité ; la valeur n'est `0` que si l'appelant n'a fourni aucune sonde pour le mesurer — rien n'a été déduit et les valeurs par opération portent encore le plancher |
| `Statistics.ResolutionLimitNanoseconds` | plus petite valeur par opération que ce run peut résoudre : la plus grande entre un tick d'horloge réparti sur les itérations, la dispersion d'un run à l'autre du surcoût déduit et la taille par opération de ce surcoût (sa borne supérieure) |
| `Statistics.ResolutionLimited` | `Avg` est égal ou inférieur à cette limite, ou au moins un échantillon n'a pas pu être mesuré du tout. Les formateurs impriment les cellules par opération comme une borne supérieure (`<limit` dans les quatre formats ; la console ajoute le marqueur `[below resolution]`, Markdown et HTML ajoutent `(below resolution)`) au lieu d'un nombre |
| `Statistics.Unmeasured` / `UnmeasuredSampleCount` | combien d'échantillons la source de mesure n'a pas pu faire avancer (un tick nul en `CpuOnly`). Ces cellules impriment `N/A`, jamais `0.000` |

Ainsi, la lecture honnête d'un résultat inférieur à la nanoseconde est **« en dessous de `<limit` ns »**, et non « 0.02 ns » : la valeur n'est pas mesurée, elle est bornée, et la borne couvre la quantification de l'horloge et la dispersion du surcoût déduit (c'est la plus grande entre le tick d'horloge, la dispersion du surcoût déduit et la taille par opération de ce surcoût ; et comme le résidu est ramené à zéro, chaque échantillon vérifie réel ≤ résidu + surcoût, donc la borne ne peut plus passer sous le plancher que ce même run a déduit). Deux autres asymétries méritent d'être rappelées : le surcoût déduit est publié comme un **total par échantillon** (divisez-le par `IterationsPerSample` pour le lire en ns/op), et le chemin synchrone comme le chemin asynchrone le mesurent, le publient et le déduisent dans cette unité ; et les octets GC (`GcInfo.AllocatedBytes`, la colonne `AllocBytes` dans les quatre formats) ont trois états — exacts sur le chemin synchrone (compteur par thread), approximatifs et marqués `~` sur le chemin asynchrone (compteur à l'échelle du processus, qui compte aussi les allocations des autres threads), et `N/A`, jamais `0`, lorsque le compteur n'a pas été collecté.

---

---

## Configuration

### Préconfigurations

| Préconfiguration | Échauffement | Échantillons | Itérations de base/Échantillon | Auto-calibrage | Cas d'Utilisation |
|--------|--------|---------|--------------------------------|----------------|----------|
| `Quick` | 100 | 10 | 1,000 | Oui | Itération rapide / CI |
| `Default` | 1,000 | 100 | 10,000 | Non | Benchmarking général |
| `Precise` | 5,000 | 200 | 50,000 | Oui | Mesures finales |

### Configuration Personnalisée

```csharp
var config = new BenchmarkConfig
{
    WarmupIterations    = 500,
    SampleCount         = 50,
    IterationsPerSample = 5000,
    RetainSamples       = true,  // Conserver les données brutes TimingSample
    AutoCalibrateIterations = true,
    MinSampleTime       = TimeSpan.FromMilliseconds(0.5),
    MaxAutoIterationsPerSample = 1_000_000,
    ForceGcBeforeBenchmark = true,  // false ignore le GC complet forcé avant le benchmark
    BoostPriorities     = true,   // relève la priorité du processus/thread pendant le run, puis la restaure
    TimingMode          = AsyncTimingMode.WallClock, // ou CpuOnly (asynchrone uniquement)
    CancellationToken   = default,                   // asynchrone uniquement ; les benchmarks synchrones l'ignorent
};

var result = Benchmark.Run("Test", action, config);
```

Lorsque l'auto-calibrage est activé, PicoBench augmente `IterationsPerSample` jusqu'à atteindre un budget minimal de temps par échantillon ou `MaxAutoIterationsPerSample`. C'est particulièrement utile pour les opérations très rapides autrement dominées par le bruit du minuteur. Définissez `ForceGcBeforeBenchmark = false` pour ignorer le GC complet forcé qui précède la phase de collecte — utile avec de nombreux benchmarks et combinaisons de paramètres.L'auto-calibrage est **optionnel** (`AutoCalibrateIterations` vaut `false` par défaut et la préconfiguration `Default` ne touche pas au nombre d'itérations configuré) : PicoBench ne gonfle jamais les itérations en silence pour faire paraître un résultat résoluble — en mode `CpuOnly`, le budget relevé est la granularité mesurée de l'horloge CPU, car toute valeur plus courte se lit comme zéro.

---

## Formateurs de Sortie

Quatre formateurs intégrés implémentent `IFormatter`, et `SummaryFormatter` fournit un assistant de résumé distinct :

```csharp
using PicoBench.Formatters;

var console  = new ConsoleFormatter();     // Tableaux console avec dessin de boîtes
var markdown = new MarkdownFormatter();    // Markdown compatible GitHub
var html     = new HtmlFormatter();        // Rapports HTML stylisés
var csv      = new CsvFormatter();         // CSV pour l'analyse de données

// Assistant statique pour les résumés de comparaison :
Console.WriteLine(SummaryFormatter.Format(suite.Comparisons));
```

Les quatre formateurs affichent le même jeu de métriques par opération — `Avg`, `P50`, `P90`, `P95`, `P99`, `StandardError` et l'écart-type relatif (colonne `RSD (%)`) — ainsi que les notes sur le compteur CPU lorsqu'elles existent. Le tableau de suites de Console porte aussi les colonnes `StdErr` et `RSD` (elles manquaient auparavant, si bien que le signal de bruit n'apparaissait pas dans la sortie par défaut) ; Console, Markdown et HTML utilisent la même unité de tableau pour les mêmes données, et le CSV reste toujours en nanosecondes (voir ci-dessous).

### Profil de précision : raw versus display

Un même chiffre a deux rôles, et les formateurs les séparent au lieu que chacun cherche son propre compromis : une valeur est soit **raw** — les nanosecondes telles que mesurées —, soit **display** — cette même valeur ramenée à l'unité qui convient au tableau.

- **Raw** (`MetricPrecision.Raw`): des nanosecondes brutes, et l'en-tête de colonne (ou le nom de colonne CSV, `Avg_ns`, `StdErr_ns`, …) indique `ns`. `CsvFormatter` écrit toujours cette forme, quelle que soit l'unité que les données préféreraient, car un fichier dont l'unité change avec l'ordre de grandeur des données n'est pas lisible par une machine.
- **Display** (`MetricPrecision.Display`): le tableau choisit **une** unité pour toutes ses colonnes par opération — `ns` en dessous de 1 000 ns, `µs` en dessous de 1 000 µs, `ms` en dessous de 1 000 ms, des secondes au-delà — et la nomme dans l'en-tête (`Avg (µs)`). Une unité par tableau, et non par cellule, pour que la colonne reste comparable : un benchmark de cinq secondes se lit `5.0` sous `Avg (s)` et son voisin à 150 ns se lit `0.0` sous le même en-tête, au lieu d'être remis à l'échelle en silence.

```csharp
var raw = new FormatterOptions { PrecisionProfile = MetricPrecision.Raw };
Console.WriteLine(new ConsoleFormatter(raw).Format(suite)); // 5000000000.0 sous "Avg (ns)"
```

Le texte affiché est identique en Console, Markdown et HTML (un test le compare caractère par caractère) et le nombre brut est toujours dans le CSV : un affichage remis à l'échelle ne devient donc jamais la seule copie d'une mesure.

### Cibles de Formatage

```csharp
formatter.Format(result);               // BenchmarkResult unique
formatter.Format(results);              // IEnumerable<BenchmarkResult>
formatter.Format(comparison);           // ComparisonResult unique
formatter.Format(comparisons);          // IEnumerable<ComparisonResult>
formatter.Format(suite);                // BenchmarkSuite complet
```

### Options du Formateur

```csharp
var options = new FormatterOptions
{
    IncludeEnvironment   = true,
    IncludeTimestamp      = true,
    IncludeGcInfo         = true,
    IncludeCpuCycles      = true,
    IncludePercentiles    = true,
    TimeDecimalPlaces     = 1,
    SpeedupDecimalPlaces  = 2,
    BaselineLabel         = "Old",
    CandidateLabel        = "New",
    PrecisionProfile      = MetricPrecision.Display, // ou .Raw ; le CSV écrit toujours raw
    OutputDirectory       = "results", // Used by WriteToFile methods
};

var formatter = new ConsoleFormatter(options);
// Également disponibles : FormatterOptions.Default, .Compact, .Minimal
```

### Sauvegarde des Résultats

```csharp
var dir = Path.Combine(AppContext.BaseDirectory, "results");
Directory.CreateDirectory(dir);

File.WriteAllText(Path.Combine(dir, "results.md"),   new MarkdownFormatter().Format(suite));
File.WriteAllText(Path.Combine(dir, "results.html"), new HtmlFormatter().Format(suite));
File.WriteAllText(Path.Combine(dir, "results.csv"),  new CsvFormatter().Format(suite));
```

### Contrat des Colonnes CSV

`CsvFormatter` écrit une ligne d'en-tête, puis des lignes de données ; une suite ajoute des lignes de commentaire `#` (`# Schema:` ligne de contrat ; lignes de métadonnées `# key,value` : `Suite`, `Description`, `Environment`, `CpuCounter`, `CpuCounterNote`, `GcInfoNote`, `Timestamp`, `Duration`, `NoiseNote`) et deux sections, `# Results` et `# Comparisons`, **chacune avec sa propre ligne d'en-tête**. Un fichier a donc plus d'une ligne d'en-tête — `pandas.read_csv(path, comment='#')` ignore les commentaires, mais vous devez découper vous-même les deux sections. La première ligne d'un fichier de résultats est cette ligne de contrat `# Schema: v2; …`, et toute ligne commençant par `#` est un commentaire que le lecteur doit ignorer.

Une ligne de métadonnées ne se poursuit jamais sur la ligne physique suivante : un saut de ligne dans une valeur est écrit sous forme des deux caractères `\n` (CRLF, CR et LF de la même façon), et la valeur est mise entre guillemets CSV si nécessaire. C'est ce qui rend `comment='#'` sûr pour une description sur plusieurs lignes.

Colonnes de résultats, dans cet ordre (options par défaut ; `IncludePercentiles`, `IncludeGcInfo`, `IncludeCpuCycles` et `IncludeTimestamp` suppriment leurs colonnes quand ils valent `false`) :

| # | Colonne | Signification |
|---|---|---|
| 1 | `Name` | nom du benchmark (mis entre guillemets s'il contient `,` `"` ou un saut de ligne ; un `=`/`+`/`-`/`@` initial est préfixé par `'`) |
| 2 | `Category` | catégorie, vide si non définie |
| 3 | `Avg_ns` | nanosecondes par opération — trois états de cellule, voir ci-dessous |
| 4 | `P50_ns` | nanosecondes médianes par opération (mêmes trois états) |
| 5-12 | `P90_ns`, `P95_ns`, `P99_ns`, `Min_ns`, `Max_ns`, `StdDev_ns`, `StdErr_ns`, `RSD_pct` | percentiles et dispersion ; `RSD_pct` est un pourcentage simple, mais les sept autres utilisent les états de cellule par opération |
| 13 | `CpuCycles` | cycles par opération ; un préfixe `~` marque un compteur à l'échelle du processus ou un proxy d'horloge (`CpuCyclesAreApproximate`), pas des cycles de thread |
| 14-16 | `GC0`, `GC1`, `GC2` | comptes de collection, ou `N/A` quand le GC n'a pas été collecté |
| 17 | `GCApproximate` | `1` quand les compteurs sont approximatifs (chemin asynchrone), `0` quand ils sont exacts, `N/A` quand ils ne sont pas collectés |
| 18 | `AllocBytes` | octets alloués pendant la fenêtre mesurée ; `~n` marque un compteur à l'échelle du processus (chemin asynchrone), `N/A` s'il n'a pas été collecté |
| 19 | `SampleCount` | nombre d'échantillons (entier) |
| 20 | `IterationsPerSample` | itérations par échantillon (entier) |
| 21 | `Timestamp` | ISO-8601 aller-retour (`o`, culture invariante) |

États de cellule d'une colonne par opération :

| Cellule | Signification |
|---|---|
| `12.5` | une valeur mesurée en nanosecondes (culture invariante, format aller-retour) |
| `<0.02` | **borne supérieure** : le run n'a pas pu résoudre la valeur au-delà de `Statistics.ResolutionLimitNanoseconds`. Le nombre après `<` est cette limite, et ce n'est pas une valeur mesurée |
| `N/A` | non mesuré (`Statistics.Unmeasured`, un delta d'horloge nul) ou non collecté (colonnes GC) |

Deux conséquences pour les consommateurs : à cause de `<0.02`, une colonne par opération n'est **pas** garantie numérique, donc des lecteurs comme pandas infèrent `object` et vous devez traiter explicitement les lignes de borne ; et `GCApproximate` a été inséré en position 17, entre `GC2` et `SampleCount`, donc **les lecteurs positionnels doivent décaler `SampleCount`/`IterationsPerSample` d'une position** (les lecteurs par nom ne sont pas affectés).

Colonnes de comparaisons : `TestCase`, `Provider`, `Avg_ns`, `Speedup`, `P50_ns`, `P90_ns`, `P99_ns`, `StdErr_ns`, `RSD_pct`, `CpuCycles`, `GC0`, `GC1`, `GC2`, `GCApproximate`, `AllocBytes`, `SampleCount`, `IterationsPerSample`. Chaque comparaison écrit deux lignes — le candidat d'abord, puis la base — et `Speedup` n'est renseigné que sur la ligne du candidat. Les cellules par opération des comparaisons passent par le même formateur que le tableau de résultats : `<limit` et `N/A` y apparaissent donc aussi, et `CpuCycles` porte le même marqueur `~` (`CpuCyclesAreApproximate`).

La ligne `# Schema:` est livrée et occupe la **première ligne du fichier** : un fichier de résultats (et un fichier de suite qui contient des résultats) commence par le contrat qui décrit les colonnes qui suivent, et une section de comparaisons écrit sa propre ligne de contrat juste avant `# Comparisons` :

```
# Schema: v2; section=results; columns=Name|Category|Avg_ns|P50_ns|P90_ns|P95_ns|P99_ns|Min_ns|Max_ns|StdDev_ns|StdErr_ns|RSD_pct|CpuCycles|GC0|GC1|GC2|GCApproximate|AllocBytes|SampleCount|IterationsPerSample|Timestamp; per-op cells (Avg_ns,P50_ns,P90_ns,P95_ns,P99_ns,Min_ns,Max_ns,StdDev_ns,StdErr_ns) = number (nanoseconds) | "<limit" (upper bound: the value is at the harness floor) | "N/A" (not measured); RSD_pct = percent; SampleCount = samples taken | IterationsPerSample = iterations per sample; CpuCycles = count | "~count" (not a thread-scoped cycle count); GC counters = count | "N/A" (not collected); GCApproximate = 1 (approximate counters) | 0 (exact) | "N/A" (not collected); AllocBytes = bytes allocated | "~bytes" (approximate: process-wide counter) | "N/A" (not collected)
# Schema: v2; section=comparisons; columns=TestCase|Provider|Avg_ns|Speedup|P50_ns|P90_ns|P99_ns|StdErr_ns|RSD_pct|CpuCycles|GC0|GC1|GC2|GCApproximate|AllocBytes|SampleCount|IterationsPerSample; per-op cells (Avg_ns,P50_ns,P90_ns,P99_ns,StdErr_ns) = number (nanoseconds) | "<limit" (upper bound: the value is at the harness floor) | "N/A" (not measured); RSD_pct = percent; Speedup = ratio (baseline avg / candidate avg, or the median of the per-round paired ratios for a direct comparison) | "N/A" (no finite ratio: a candidate average of zero is unbounded, a non-finite candidate average is unmeasurable, or too few usable paired rounds); SampleCount = samples taken | IterationsPerSample = iterations per sample; CpuCycles = count | "~count" (not a thread-scoped cycle count); GC counters = count | "N/A" (not collected); GCApproximate = 1 (approximate counters) | 0 (exact) | "N/A" (not collected); AllocBytes = bytes allocated | "~bytes" (approximate: process-wide counter) | "N/A" (not collected)
```

`v2` est la forme du Batch 0 — les trois états de cellule par opération ci-dessus plus `GCApproximate` et `AllocBytes`. La liste `columns=` est dérivée de la ligne d'en-tête réellement écrite : elle ne peut donc pas dériver des tableaux ci-dessus et ne nomme jamais une colonne qu'une option a retirée ; `section=` distingue les deux lignes de contrat. Un lecteur doit ignorer toute ligne commençant par `#` et lire l'ordre des colonnes dans la liste `columns=` au lieu de le coder en dur.

---

## Modèle de Résultats

| Type | Description |
|------|-------------|
| `BenchmarkResult` | Nom, Catégorie, Étiquettes, Statistiques, Échantillons, ItérationsParÉchantillon, NombreDÉchantillons, Horodatage |
| `ComparisonResult` | Nom, Catégorie, Étiquettes, Base, Candidat, Accélération, PourcentageAmélioration, **Outcome**, **IsFasterKnown**, **Interval**, IsFaster |
| `BenchmarkSuite` | Nom, Description, Résultats, Comparaisons, Environnement, Durée, Horodatage |
| `ComparisonOutcome` | Énumération : `Unknown` (aucun ratio n'a pu être calculé), `Inconclusive` (à l'intérieur de la bande morte de 5%, ou l'intervalle contient encore la parité), `Faster`, `Slower` |
| `ComparisonInterval` | Low, High, Contains(value), ToString() — intervalle à 95% sans hypothèse de distribution de la médiane des ratios appariés |
| `Statistics` | `Avg`, `P50`, `P90`, `P95`, `P99`, `Min`, `Max`, `StdDev`, `StandardError`, `RelativeStdDevPercent`, `CpuCyclesPerOp`, **CpuCyclesAreApproximate**, **OverheadNs**, **ResolutionLimitNanoseconds**, **ResolutionLimited**, **Unmeasured**, **UnmeasuredSampleCount**, GcInfo, HasHighVariance |
| `TimingSample` | NanosecondesÉcoulées, MillisecondesÉcoulées, TicksÉcoulés, CyclesCpu, **CpuCyclesAreApproximate**, GcInfo |
| `GcInfo` | Gen0, Gen1, Gen2, Total, EstZéro, IsApproximate, **AllocatedBytes**, **AllocatedBytesAreApproximate** |
| `EnvironmentInfo` | OS, Architecture, VersionRuntime, NombreProcesseurs, Mode d'exécution, Configuration, type / disponibilité / signification du compteur CPU, étiquettes personnalisées |

Sémantique des membres ajoutés par le travail sur la fidélité de mesure :

| Membre | Contrat |
|---|---|
| `ComparisonResult.Outcome` | Verdict à trois valeurs ; `Faster`/`Slower` exigent la bande morte de 5% **et** un intervalle qui exclut 1 |
| `ComparisonResult.IsFasterKnown` | `Outcome != Unknown` — « les deux voies ont été comparées » (elles peuvent encore rester indiscernables) |
| `ComparisonResult.IsFaster` | `Outcome == Faster` uniquement. Plus étroit que l'ancien `Speedup > 1.0` : une différence à l'intérieur de la bande morte n'est plus « plus rapide » |
| `ComparisonResult.Interval` | `ComparisonInterval?` ; `null` quand la comparaison a été construite à partir de deux résultats indépendants plutôt qu'à partir de rounds entrelacés |
| `Statistics.ResolutionLimited` | La valeur par opération est une borne supérieure (`<limit`), pas une mesure |
| `Statistics.UnmeasuredSampleCount` / `Unmeasured` | Échantillons pour lesquels la source de mesure n'a pas pu avancer ; leurs cellules par opération sont `N/A` |
| `Statistics.CpuCyclesAreApproximate` | `CpuCyclesPerOp` est à l'échelle du processus (asynchrone) ou un proxy d'horloge monotone (macOS), et non des cycles de thread : les formateurs le préfixent par `~` |
| `TimingSample.CpuCyclesAreApproximate` | Même indicateur au niveau de l'échantillon ; `Statistics` l'agrège par OU logique |

---

## Architecture

```
src/
+-- PicoBench/                        # Bibliothèque principale (netstandard2.0)
|   +-- Benchmark.cs                   # API impérative (Run, Compare, RunScoped)
|   +-- BenchmarkRunner.cs             # Point d'entrée basé sur les attributs (Run<T>)
|   +-- BenchmarkConfig.cs             # Configuration avec préconfigurations
|   +-- Attributes.cs                  # 7 attributs de benchmark
|   +-- IBenchmarkClass.cs             # Interface émise par le générateur
|   +-- Runner.cs                      # Flux de chronométrage bas niveau et création d'échantillons
|   +-- Runner.Gc.cs                   # Ligne de base GC et calcul des deltas
|   +-- Runner.Cpu.cs                  # Implémentation du compteur CPU spécifique à la plateforme
|   +-- StatisticsCalculator.cs        # Calcul des percentiles / statistiques
|   +-- Models.cs                      # Types de résultats
|   +-- Formatters/
|       +-- IFormatter.cs              # IFormatter, FormatterOptions & FormatterBase
|       +-- ConsoleFormatter.cs        # Tableaux console avec dessin de boîtes
|       +-- MarkdownFormatter.cs       # Tableaux Markdown GitHub
|       +-- HtmlFormatter.cs           # Rapports HTML stylisés
|       +-- CsvFormatter.cs            # Export CSV
|       +-- SummaryFormatter.cs        # Résumé victoires/défaites
|
+-- PicoBench.Generators/            # Générateur de source (netstandard2.0)
    +-- BenchmarkGenerator.cs          # Point d'entrée IIncrementalGenerator
    +-- BenchmarkClassAnalyzer.cs      # Analyse et diagnostics Roslyn
    +-- CSharpLiteralFormatter.cs      # Formatage des littéraux C# pour les paramètres émis
    +-- DiagnosticDescriptors.cs       # Définitions des diagnostics du générateur
    +-- Emitter.cs                     # Émetteur de code C# (sécurisé AOT)
    +-- Models.cs                      # Modèles d'analyse Roslyn
```

---

## Caractéristiques Spécifiques à la Plateforme

| Caractéristique | Windows | Linux | macOS |
|---------|---------|-------|-------|
| Chronométrage | Stopwatch | Stopwatch | Stopwatch |
| Suivi GC (Gen0/1/2) | Oui | Oui | Oui |
| Comptage de cycles CPU, synchrone | `QueryThreadCycleTime` (à l'échelle du thread) | `perf_event_open` par thread (quand `perf_event_paranoid` ≤ 2) | `mach_absolute_time`, un **proxy temporel** — signalé `~` |
| Comptage de cycles CPU, asynchrone | `QueryProcessCycleTime` (à l'échelle du processus) — signalé `~` | `perf_event` à l'échelle du processus — signalé `~` | `mach_absolute_time` — signalé `~` |
| Augmentation de priorité de processus | Oui (avec portée, restaurée) | Oui (avec portée, restaurée) | Oui (avec portée, restaurée) |

Sous macOS, le compteur CPU exporté est un proxy *temporel* monotone à haute résolution et non des comptes de cycles architecturaux : la valeur avance avec le temps réel, pas avec les instructions exécutées, et est donc signalée `CpuCyclesAreApproximate` et imprimée avec `~`. Le même indicateur est utilisé pour le chemin asynchrone, dont le compteur à l'échelle du processus inclut le travail effectué par d'autres threads. `EnvironmentInfo` et la sortie des formateurs exposent explicitement les deux distinctions.

---

## Exemples

| Exemple | Style d'API | Description |
|--------|-----------|-------------|
| `StringVsStringBuilder` | Impérative | Compare `string +=`, `StringBuilder` et `StringBuilder` avec capacité |
| `AttributeBased` | Basée sur les attributs | Même comparaison en utilisant `[Benchmark]`, `[Params]` et le générateur de source |
| `CollectionBenchmarks` | Basée sur les attributs | Recherche List vs Dictionary vs HashSet - montre chaque attribut |
| `AsyncBenchmarks` | Attribut (asynchrone) | Point d'entrée asynchrone et cycle de vie mixte : `BenchmarkRunner.RunAsync<T>()`, `[GlobalSetup]`/`[IterationSetup]` asynchrones, `[Benchmark]` renvoyant `Task`, et `SummaryFormatter` |

```bash
dotnet run --project samples/StringVsStringBuilder -c Release --framework net11.0
dotnet run --project samples/AttributeBased -c Release --framework net11.0
dotnet run --project samples/CollectionBenchmarks -c Release --framework net11.0
dotnet run --project samples/AsyncBenchmarks -c Release --framework net11.0
```

---

## Comparaison avec BenchmarkDotNet

| Caractéristique | PicoBench | BenchmarkDotNet |
|---------|-----------|----------------|
| Dépendances | 1 polyfill BCL | Nombreuses |
| Taille du package | Petite | Grande |
| Framework cible | netstandard2.0 | net6.0+ |
| Support AOT | Générateur de source | Basé sur la réflexion |
| API d'attributs | `[Benchmark]`, `[Params]` | `[Benchmark]`, `[Params]` |
| Temps de configuration | Instantané | Secondes |
| Formats de sortie | 5 | 10+ |
| Profondeur statistique | Bonne | Étendue |
| Cas d'utilisation | Tests A/B rapides, CI, applications AOT | Analyse détaillée, publications |

---

## Licence

Licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## Compilation et Publication

```bash
dotnet build --configuration Release
dotnet test --configuration Release
```

Les versions suivent la règle PicoHex `<année>.<x>.<y>` : **x** augmente quand l'API publique change, **y** sinon. La décision vient de la baseline d'API commitée dans `api/PicoBench.public.txt`, qui contient toujours la surface du dernier release. Si la baseline est absente, amorcez-la une fois avec `pwsh ./scripts/release.ps1 -Bootstrap -FromTag <last-tag>`.

```bash
# afficher le delta d'API et la prochaine version
pwsh ./scripts/release.ps1 -DryRun

# couper le release : rafraîchir api/, commit chore(release): v<version>, taguer, push
pwsh ./scripts/release.ps1 -Push
```

Le tag poussé déclenche la pipeline de release GitHub Actions : tests, pack de chaque paquet à la version du tag, publication sur [NuGet.org](https://www.nuget.org/packages/PicoBench). Pour combler le délai d'indexation des dépôts frères, la même version peut être empaquetée dans le feed local déclaré dans `NuGet.config` :

```bash
dotnet pack src/PicoBench/PicoBench.csproj -c Release -o artifacts/nupkg -p:Version=<version>
```

## Contribution

1. Forkez le dépôt
2. Créez une branche de fonctionnalité
3. Effectuez des modifications avec des tests
4. Soumettez une pull request
