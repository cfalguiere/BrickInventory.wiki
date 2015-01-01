describe('bricksFactory test', function(){

    describe('when I call factory', function(){
        beforeEach(module('BrickInventoryApp.services'));
        beforeEach(module('BrickInventoryApp.factories'));
        it('returns a list of 6 bricks', inject(function(bricksFactory){

           expect( bricksFactory.length ).toEqual( 6) ;

        }))
    })

});

factory depend de service