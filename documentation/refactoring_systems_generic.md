# Plan de Refactorisation : Systèmes Génériques

## Problème Actuel

Les systèmes sont trop spécifiques et dupliqués :
- **ProjectileSystem** : Identique entre Solo et Multi (duplication)
- **ScrollingSystem** : Identique entre Solo et Multi (duplication)
- **PlayerDirectionSystem** : Quasi-identique avec une petite différence (skinIndex)
- **CollisionSystem** : Solo gère projectiles/enemies, Multi seulement floor/ceiling
- **WeaponSystem** : Solo tire réellement, Multi seulement animation visuelle
- **DebugSystem** : FlappyDebugSystem duplique le DebugSystem avec filtres personnalisés
- **ExplosionSystem** : Probablement identique

## Solution : Systèmes Génériques dans modules/ECS

### 1. Systèmes à déplacer dans modules/ECS (identiques)

#### ProjectileSystem
- **Statut** : 100% identique entre Solo et Multi
- **Action** : Déplacer dans `modules/ECS/include/ECS/Systems/Projectile.hpp`
- **Utilisation** : Utiliser directement depuis modules/ECS dans Solo et Multi

#### ScrollingSystem  
- **Statut** : 100% identique entre Solo et Multi
- **Action** : Déplacer dans `modules/ECS/include/ECS/Systems/Scrolling.hpp`
- **Utilisation** : Utiliser directement depuis modules/ECS

#### ExplosionSystem
- **Statut** : À vérifier, probablement identique
- **Action** : Si identique, déplacer dans `modules/ECS/include/ECS/Systems/Explosion.hpp`

### 2. Systèmes à rendre génériques avec paramètres

#### PlayerDirectionSystem
- **Problème** : Solo prend `skinIndex` en paramètre, Multi le calcule depuis rect
- **Solution** : Créer un système générique avec callback/fonction pour obtenir le skin
```cpp
class PlayerDirectionSystem : public ecs::ASystem {
public:
    using SkinOffsetGetter = std::function<int(ecs::Registry&, ecs::Entity, ecs::Rect*)>;
    
    PlayerDirectionSystem(SkinOffsetGetter getter = nullptr);
};
```

#### CollisionSystem
- **Problème** : Solo gère projectiles/enemies/floor/ceiling, Multi seulement floor/ceiling
- **Solution** : Système générique avec callbacks configurables
```cpp
class CollisionSystem : public ecs::ASystem {
public:
    using CollisionHandler = std::function<void(ecs::Registry&, ecs::Entity, ecs::Entity)>;
    
    struct Config {
        bool checkProjectileEnemy = false;
        bool checkPlayerFloor = true;
        bool checkEnemyFloor = false;
        CollisionHandler onProjectileEnemyHit = nullptr;
        CollisionHandler onEnemyKilled = nullptr;
    };
    
    CollisionSystem(const std::shared_ptr<eng::IRenderer>& renderer, 
                    bool& showDebug,
                    const Config& config = Config{});
};
```

### 3. Systèmes à rendre configurables

#### DebugSystem
- **Problème** : FlappyDebugSystem duplique le code pour filtrer les pipes
- **Solution** : Ajouter des filtres configurables
```cpp
class DebugSystem : public ecs::ASystem {
public:
    using EntityFilter = std::function<bool(ecs::Registry&, ecs::Entity)>;
    using ShapeDrawer = std::function<void(const std::string&, float, float, float)>;
    
    DebugSystem(const std::shared_ptr<eng::IRenderer>& renderer,
                bool& showDebug,
                EntityFilter filter = nullptr,
                ShapeDrawer customDrawer = nullptr);
};
```

### 4. Systèmes à garder spécifiques (logique vraiment différente)

#### WeaponSystem
- **Raison** : Solo tire réellement (création de projectiles), Multi seulement animation
- **Action** : Garder séparés mais extraire les parties communes (gestion du charge, animation)

## Plan d'Implémentation

### Phase 1 : Systèmes identiques (facile)
1. Déplacer `ProjectileSystem` dans modules/ECS
2. Déplacer `ScrollingSystem` dans modules/ECS
3. Vérifier et déplacer `ExplosionSystem` si identique
4. Mettre à jour les includes dans Solo/Multi

### Phase 2 : Systèmes avec paramètres (moyen)
1. Créer `PlayerDirectionSystem` générique dans modules/ECS
2. Créer `CollisionSystem` générique avec Config
3. Migrer Solo et Multi vers les nouveaux systèmes

### Phase 3 : Systèmes configurables (plus complexe)
1. Étendre `DebugSystem` avec filtres et callbacks
2. Supprimer `FlappyDebugSystem` et utiliser le DebugSystem configuré

### Phase 4 : Nettoyage
1. Supprimer les anciens systèmes dupliqués
2. Mettre à jour tous les `setupScenes()` pour utiliser les nouveaux systèmes
3. Tests complets

## Bénéfices

1. **Réduction de code** : ~500-1000 lignes de duplication supprimées
2. **Maintenabilité** : Un seul endroit pour corriger les bugs
3. **Cohérence** : Comportement identique entre Solo et Multi
4. **Extensibilité** : Plus facile d'ajouter de nouveaux jeux (comme Flappy Bird)
5. **Testabilité** : Systèmes génériques plus faciles à tester

## Risques

1. **Breaking changes** : Nécessite de modifier tous les setupScenes()
2. **Performance** : Callbacks peuvent avoir un overhead (minimal)
3. **Complexité** : Les systèmes configurables peuvent être plus difficiles à comprendre

## Recommandation

Commencer par la **Phase 1** (systèmes identiques) qui apporte un bénéfice immédiat avec peu de risque.

