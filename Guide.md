
## Worker(name)
### run_func_async
> .run_func_async(func: Callable, args: tuple=None, kwargs: dict=None, wrapper=TimeoutWrapper(1), **ekwargs)

`func` with run in a separate thread as an async function or a conventional function.
`args` and `kwargs` will be passed to `func`. `func` will be processed by `wrapper`.

## Workforce(workspaces=1)
### schedule
> .schedule(func: Callable, task_type='default', **kwargs)

Will schedule `func` to run in a separate thread using the 'default' worker.
`kwargs` can be added for method `run_func_async` namely:
* `args`
* `kwargs`
* `wrapper`
* `callback`

### task
> .task(*eargs, *ekwargs)

A decorator to add workforce methods to functions.
* .s(*args, **kwargs)(**schedule_kwargs)
* .q(*args, **kwargs)(channel_key)
