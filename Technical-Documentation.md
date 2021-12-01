# Services
## Session Service
- resetSession(): void
- getCurrentSession(): SessionModel

## Player Service
- getAll(): PlayerModel[]
- getById(id: string): PlayerModel
- createPlayer(model: CreatePlayerModel): PlayerModel
- updatePlayer(id: string, model: PlayerModel): PlayerModel
- updatePlayerStat(id: string, statCode: StatCodeEnum, statPoint: int): PlayerModel
- updateWorkerStat(id: string, statCode: StatCodeEnum, statPoint: int): PlayerModel

## Resource Service
- getAll(): ResourceModel[]
- getById(id: string): ResourceModel
- getByCode(code: string): ResourceModel
- getByWorkerId(workerId: string): ResourceModel[]

## Worker Service:
- getAll(): WorkerModel[]
- getById(id: string): WorkerModel
- getByCode(code: WorkerCodeEnum): WorkerModel
- getByColor(color: WorkerColorEnum): WorkerModel[]

## Character Service
- getAll(): CharacterModel[]
- getById(id: string): CharacterModel