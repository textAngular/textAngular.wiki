color: {
   display: "<span class='barBtn'><button type='button' colorpicker class='btn btn-default' ng-class='displayActiveToolClass(active)' ng-disabled='showHtml()'><i class='fa fa-font'></i></button></span>",
       action: function(color) {
          if (color !== '') {
            return this.$parent.wrapSelection('foreColor', color);
          }
       }
},