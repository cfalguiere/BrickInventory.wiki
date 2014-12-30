# Jour2, Les couleurs

Le principe est assez voisin de celui des formes. Les difficultées sont causées par le mapping entre les codes couleurs que j'ai dans le référentiel, et les noms de couleur que j'affiche pour l'utilisateur.


    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="(brick.show && brick.colorFilter && brick.shapeFilter)">
        <td>{{$index + 1}}</td>
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
	    <td>{{brick.itemId}}</td>
	    <td>{{brick.itemType}}</td>
	    <td>{{brick.groupName}}</td>
            <td>{{brick.colorName}}</td>
            <td>{{brick.itemName}}</td>
            <td>{{brick.count}}/{{brick.quantity}} </td>
	    <td><button class="btn btn-default" ng-click="found(brick)">Found</button></td>
      </tr>
    </tbody>

                   <select ng-model="selectedColor" ng-options="color.name for color in colorsList"
                           ng-click="filterByColor(selectedColor)">
                       <option value="">-- choose color --</>    
                   </select>



    describe('when I call selectColors', function(){
        beforeEach(module('BrickInventoryApp.services'));
        it('returns a list of color tuples', inject(function(colorsService){ 
          
          var brickList = [ { colorId: 5 }, { colorId: 0 } ];
                                             
          expect( colorsService.selectColors(brickList) ).toEqual( [ { name: "Red", id:5}, { name: "Undefined", id:0 } ]) ;

        }))
    })


    describe('when I call selectColorIds', function(){
        beforeEach(module('BrickInventoryApp.services'));
        it('returns 5 0', inject(function(colorsService){ 
          
          var brickList = [ { colorId: 5 }, { colorId: 5 }, { colorId: 0 } ];
                                             
          expect( colorsService.selectColorIds(brickList) ).toEqual( [ 5, 0 ] ) ;

        }))
    })


    describe('when I call getColorName(5)', function(){
        beforeEach(module('BrickInventoryApp.services'));
        it('returns Red', inject(function(colorsService){ 
          
          expect( colorsService.getColorName(5) ).toEqual( "Red" ) ;

        }))
    })

    describe('when I call fillColorNames', function(){
        beforeEach(module('BrickInventoryApp.services'));
        it('the bricks have colorNames', inject(function(colorsService){ 
          
          var brickList = [ { colorId: 5 } ];
          colorsService.fillColorNames(brickList) 
          expect( brickList ).toEqual(  [ { colorId: 5, colorName: "Red" } ] ) ;

        }))
    })



bricksServiceModule.service("colorsService", function() {
     var self = this;

     var colors = [
       {name:'Black', id:999},
       {name:'White', id:999},
       {name:'Red', id:5},
       {name:'Brown', id:88},
       {name:'Green', id:999},
       {name:'Yellow', id:999},
       {name:'Undefined', id:0}
     ];

    this.getColorName = function(id) {
      function match(anId) {
        return anId == id;
      }
      return colors
              .filter( function (element) { return match(element.id); } )
              .map( function (element) {return element.name;} )[0];
    }


    function uniqueColorIds(brickList) {
        var seen = {};
        var out = [];
        var len = brickList.length;
        var k = 0;
        for(var i = 0; i < len; i++) {
           var item = brickList[i].colorId;
           if (seen[item] !== 1) {
               seen[item] = 1;
               out[k++] = item;
           }
        }
        return out;
    }

    this.selectColorIds = function(brickList) {
      return uniqueColorIds(brickList);
    }

    this.selectColors = function(brickList) {
      var colorList = [];
      var colorIdIndex = uniqueColorIds(brickList);

      function isInIndex(id) {
        return colorIdIndex.indexOf(id) > -1;
      }


      colorList = colors.filter( function (element) { return isInIndex(element.id); } )


      return colorList;
    }

    
    this.fillColorNames = function(brickList) {
      angular.forEach( brickList, function(brick) {
        brick.colorName = self.getColorName(brick.colorId);
      });
    }




    $scope.colorsList = colorsService.selectColors($scope.bricksList);
    $scope.selectedColor = null; 
    $scope.filterByColor = function(selectedColor) {
      if (selectedColor == null) {
        angular.forEach($scope.bricksList, function(brick) { 
          brick.colorFilter = true;
        } )
      } else {
        angular.forEach($scope.bricksList, function(brick) { 
          brick.colorFilter = (brick.colorId == selectedColor.id);
        } )
      }
    };
