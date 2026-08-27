- IS - A: one class is a child of one parent class 
- HAS - A: one class includes many classes inside, one interface has many implementation 
interface FlyBehavior {

    void fly();

}
class FlyWithWings implements FlyBehavior {

}

class CannotFly implements FlyBehavior {

}
class Duck {

    private FlyBehavior flyBehavior;


    void fly(){

        flyBehavior.fly();

    }
}
Duck duck = new Duck(
    new FlyWithWings()
);  