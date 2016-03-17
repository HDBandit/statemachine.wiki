Proyecto de concepto sobre la creación de objetos de dominio con gestión de estados mediante una FSM (Finite State Machine).

Queremos diseñar un objeto de dominio llamado Order, que tiene un estado. A este estado se le pueden aplicar transiciones llevándolo a otro estado. En la siguiente imágen se observa todos los estados y transiciones que soporta nuestro objeto Order.

![](https://raw.githubusercontent.com/HDBandit/statemachine/master/statemachine.jpg)

[Ver ampliada máquina de estado de Order](https://raw.githubusercontent.com/HDBandit/statemachine/master/statemachine.jpg)

Una vez tenemos definido nuestra máquina de estados, implementamos nuestra factoria para obtener máquina de estados para el objeto Order. Esta factoría configura todas las transiciones posibles y sus listeners asociados a cada estado, tal como se aprecia en el siguiente código.

```java
 public static FSM<OrderEvent, OrderStatus> getInstance(OrderStatus initialStatus) {
        Set<Transition<OrderEvent, OrderStatus>> transitions = new HashSet<>();
        // define transitions
        transitions.add(new Transition<OrderEvent, OrderStatus>(OrderStatus.PENDING, OrderEvent.CONFIRM, OrderStatus.IN_PROGRESS));
        transitions.add(new Transition<OrderEvent, OrderStatus>(OrderStatus.IN_PROGRESS, OrderEvent.DELIVERED, OrderStatus.COMPLETED));
        transitions.add(new Transition<OrderEvent, OrderStatus>(OrderStatus.REJECTED, OrderEvent.CONFIRM, OrderStatus.PENDING));
        transitions.add(new Transition<OrderEvent, OrderStatus>(OrderStatus.IN_PROGRESS, OrderEvent.CANCELED, OrderStatus.REJECTED));
        transitions.add(new Transition<OrderEvent, OrderStatus>(OrderStatus.REJECTED, OrderEvent.CANCELED, OrderStatus.REJECTED));
        transitions.add(new Transition<OrderEvent, OrderStatus>(OrderStatus.PENDING, OrderEvent.CANCELED, OrderStatus.REJECTED));
       
        StandardFSM<OrderEvent, OrderStatus> machine = new StandardFSM<>(initialStatus, transitions);
        // define action listeners
        machine.registerActionListener(OrderStatus.IN_PROGRESS, ()-> System.out.println("La orden esta pendiente!!"));
        machine.registerActionListener(OrderStatus.COMPLETED, ()-> System.out.println("La orden ha sido completada!!"));
        machine.registerActionListener(OrderStatus.REJECTED, ()-> System.out.println("La orden ha sido rejectada!!"));
        machine.registerActionListener(OrderStatus.PENDING, ()-> System.out.println("La orden esta pendiente!!"));
        
        return machine;
     }
```

Ya tenemos nuestra factoría para crear las máquinas de estados el siguiente paso es integrarlo en nuestro objeto de dominio Order.

```java
@Entity
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
    
    private OrderStatus orderStatus;

    //  La marcamos como transient para no persistirla.
    //  Únicamente se persistirá la column orderStatus
    @Transient
    private FSM<OrderEvent, OrderStatus> fsm;
    
    public Order() {
        this.fsm = OrderFSMFactory.getInstance();
    }
    
    // Tras recuperarse la entidad de base de datos se inicializa una máquina de estados
    // con el estado recuperado de bd.
    @PostLoad
    public void updateFSM() {
        this.fsm = OrderFSMFactory.getInstance(orderStatus);
    }

    // Siempre que se pida el status , se delega a la máquina de estados
    public OrderStatus getStatus() {
        return fsm.getStatus();
    }

    // CON LA MÁQUINA DE ESTADOS SOLO SE INTERACTÚA ENVIANDO EVENTOS!!
    public void sendEvent(OrderEvent orderEvent) {
        this.fsm.sendEvent(orderEvent);
    }   
}
```

## Detalles de implementación

Hemos creado esta interface FSM, que define el comportamiento estándard de una FSM. Está parametrizada para que se pueda definir el tipo del evento y el tipo del estado.

```java
public interface FSM <E, S> {
    
    void sendEvent(E event);
    
    S getStatus();

}
```

Y hemos hecho una implementación base del contrato.

```java
public class StandardFSM<E, S> implements FSM<E, S>{
    
    private Set<Transition<E, S>> transitions;
    private HashMap<S, List<ActionListener>> actionListeners;
    private S status;
    
    public StandardFSM(Set<Transition<E, S>> transitions) {
        this.transitions = transitions;
    }
    
    public StandardFSM(S status, Set<Transition<E, S>> transitions) {
        this.transitions = transitions;
        this.status = status;
    }
    
    public void registerActionListener(S status, ActionListener actionListener) {
        if (!actionListeners.containsKey(status)) {
            actionListeners.put(status, new ArrayList<>());
        }
        actionListeners.get(status).add(actionListener);
    }

    @Override
    public void sendEvent(E event) {
        for (Transition<E, S> transition : transitions) {
            if (transition.getFrom().equals(status) && transition.getEvent().equals(event)) {
                this.status = transition.getTo();
                actionListeners.get(this.status).stream().forEach(a -> a.action());
                return;
            }
        }
        throw new IllegalArgumentException(String.format("No transition defined from status: %s with event: %s", status, event));
    }

    @Override
    public S getStatus() {
        return status;
    }  
}
```