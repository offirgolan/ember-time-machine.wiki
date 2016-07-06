### Properties

#### canUndo ( _Boolean_ )

Determines if undo operations can be done

#### canRedo ( _Boolean_ )

Determines if redo operations can be done

### Methods

#### undo ( _numUndos_ , _options_ )

Undo the specified amount of changes that were recorded on the root machine and its children

_Params:_

  - numUndos ( __Number__ ): Amount of undo operations to do. Defaults to 1
  - options  ( __Object__ ):
    - on       ( __Array__ ): Only run undo operations on the given keys
    - excludes ( __Array__ ): Exclude undo operations on the given keys

_Returns:_

(  __Array__ )  All records that were undone

```javascript
timeMachine.undo(); // Undo the last recorded change
timeMachine.undo(5, { on: ['firstName'] }); // Undo the last 5 changes to firstName
```

#### undoAll ( _options_ )

Undo all changes that were recorded on the root machine and its children

_Params:_

  - options  ( __Object__ ):
    - on       ( __Array__ ): Run all undo operations on the given keys
    - excludes ( __Array__ ): Exclude undo operations on the given keys

_Returns:_

(  __Array__ )  All records that were undone

```javascript
timeMachine.undoAll();
timeMachine.undoAll({ on: ['tasks.@each.isCompleted'], excludes: ['tasks.0.isCompleted'] });
```

#### redo ( _numRedos_, _options_ )

Redo the specified amount of changes that were undone on the root machine and its children

_Params:_

  - numRedos ( __Number__ ): Amount of redo operations to do. Defaults to 1
  - options  ( __Object__ ):
    - on       ( __Array__ ): Only run redo operations on the given keys
    - excludes ( __Array__ ): Exclude redo operations on the given keys

_Returns:_

(  __Array__ )  All records that were redone

```javascript
timeMachine.redo(); // Redo the last undo operation
timeMachine.redo(5, { on: ['firstName'] }); // Redo the last 5 undo operation to firstName
```

#### redoAll ( _options_ )

Redo all changes that were undone on the root machine and its children

_Params:_

  - options  ( __Object__ ):
    - on       ( __Array__ ): Run all redo operations on the given keys
    - excludes ( __Array__ ): Exclude redo operations on the given keys

_Returns:_

(  __Array__ )  All records that were redone

```javascript
timeMachine.redoAll();
timeMachine.redoAll({ on: ['tasks.@each.isCompleted'], excludes: ['tasks.0.isCompleted'] });
```

#### commit ( )

Clears all recorded changes and resets the state of the root machine and all its children

```javascript
timeMachine.commit();
```

#### invoke ( _methodName_, _...args_ )

Invokes the named method on the receiver or on every object if the receiver is an array

_Params:_

  - methodName ( __String__ )   : The name of the method
  - args       ( __Object...__ ): Optional arguments to pass

_Returns:_

(  __Unknown__ )  Values from calling invoke

```javascript
timeMachine.invoke('save'); // === timeMachine.get('content').save();
timeMachine.invoke('set', 'foo', 'bar'); // === timeMachine.get('content').set('foo', 'bar');
```


#### printRecords ( properties )

Neatly prints all current records to console

_Params:_

  - properties ( __Array__ )   : Override for which properties to be displayed

```javascript
timeMachine.printRecords();
timeMachine.printRecords(['key', 'before', 'after']);
```