[question]: https://github.com/garevna/js-course/blob/master/ico/question-25.png
[yes-25]: https://github.com/garevna/js-course/blob/master/ico/yes-25.png
[yes-30]: https://github.com/garevna/js-course/blob/master/ico/yes-30.png

[ico20]: https://github.com/garevna/js-course/blob/master/ico/a-level-20.png
[ico25]: https://github.com/garevna/js-course/blob/master/ico/a-level-25.png

[hw-20]: https://github.com/garevna/js-course/blob/master/ico/briefcase-20.png
[hw-30]: https://github.com/garevna/js-course/blob/master/ico/briefcase-30.png

[cap]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png

[warn]: https://github.com/garevna/js-course/blob/master/ico/warning-25.png

[link]: https://github.com/garevna/js-course/blob/master/ico/link-20.png

[error]: https://github.com/garevna/js-course/blob/master/ico/no_entry-25.png

[file]: https://github.com/garevna/js-course/blob/master/ico/pencil-20.png

[folder]: https://github.com/garevna/js-course/blob/master/ico/folder-20.png

[wink]: https://github.com/garevna/js-course/blob/master/ico/wink-20.png


# ![ico25] Builder

Чем шаблон строитель отличается от фабрики:

#### ![cap] 

```js
function userBuilder ( userName = "", birthday = "", speciality = "", hobby = "" ) {
    const user = {
        defaultData: new Date( 2000, 10, 15 ).toLocaleString().split(", ")[0],
        family: {
            mother: {},
            father: {},
            sisters: [],
            brothers: [],
            wife: {},
            children: []
        }
    }

    user.setName = function ( name ) {
        this.fullName = name
    }

    user.setMotherName = function ( name ) {
        this.family.mother.fullName = name
    }
    user.setFatherName = function ( name ) {
        this.family.father.fullName = name
    }
    user.createNewHuman = function ( params ) {
        params = params ? params : {}
        params.name = params.name ? params.name : ""
        params.birthday = params.birthday ? params.birthday : this.defaultData
        params.speciality = params.speciality ? params.speciality : ""
        return {
            name: params.name,
            birthday: params.birthday,
            speciality: params.speciality
        }
    }
    user.addFamilyMember = function ( role, memberParams ) {
        if ( Object.keys( this.family ).indexOf ( role ) < 0 ) return
        
        Array.isArray( this.family [ role ] ) ?
            this.family [ role ].push ( this.createNewHuman ( memberParams )) : 
            this.family [ role ] = this.createNewHuman ( memberParams )
    }
    
    let newUser = Object.create ( user )
    newUser.name = userName
    newUser.birthday = birthday
    newUser.speciality = speciality
    newUser.hobby = hobby
    return newUser
}

var user1 = userBuilder ( "Henry", "05/09/200", "developer", "fishing" )

user1.addFamilyMember ( "mother", { name: "Mary", birthday: "04/08/1974", speciality: "teacher" } )
user1.addFamilyMember ( "sisters", { name: "Helen", birthday: "04/08/1998", speciality: "student" } )
```