## Objects

__Setup__

```javascript
import TimeMachine from 'ember-time-machine';

const content = Ember.Object.create({
  firstName: 'Offir'
});

const timeMachine = TimeMachine.Object.create({ content });
```

__Manipulate__

```javascript
timeMachine.get('firstName'); // --> 'Offir'
timeMachine.set('lastName', 'Golan');
```

__Undo & Redo__

```javascript
timeMachine.get('lastName'); // --> 'Golan'
timeMachine.undo();
timeMachine.get('lastName'); // --> undefined
timeMachine.redo();
timeMachine.get('lastName'); // --> 'Golan'
```

## Arrays

__Setup__

```javascript
import TimeMachine from 'ember-time-machine';

const timeMachine = TimeMachine.Array.create({ content: Ember.A([ 'offir' ]) });
```

__Manipulate__

```javascript
timeMachine.get('firstObject'); // --> 'Offir'
timeMachine.pushObject('Golan');
```

__Undo & Redo__

```javascript
timeMachine.objectAt(1); // --> 'Golan'
timeMachine.undo();
timeMachine.objectAt(1); // --> undefined
timeMachine.redo();
timeMachine.objectAt(1); // --> 'Golan'
```