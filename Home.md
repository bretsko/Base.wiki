
# Types

  - [AccessMod](AccessMod)
  - [Comment](Comment)
  - [Comment.Style](Comment_Style)
  - [FuncDecl](FuncDecl):
    func print(\_ str1: Str?, \_ str2: Str?) -\> Str? { ... }
  - [FuncInterface](FuncInterface):
    func print(\_ str1: Str?, \_ str2: Str?) -\> Str?
  - [InitDecl](InitDecl):
    init?(\_ str1: Str?, \_ str2: Str?) {}
  - [InitInterface](InitInterface):
    init?(\_ str1: Str?, \_ str2: Str?)
  - [Arg](Arg):
    "cat: Cat"
  - [FuncArg](FuncArg):
    \_ str1: Str?
  - [Property](Property):
    (public) var cat: Cat
  - [VarType](VarType):
    Variable type
  - [TypeName](TypeName):
    any type name, for ex "Str?"
  - [CaseList](CaseList):
    enum case list, can have diff formats
    case cat, dog, etc or each case on diff line, or several lines with groups of cases
  - [CaseObj](CaseObj):
    enum case which can be repr-d in 3 ways: rawValue, nested value or just case
    Supported formats: case cat, case cat = "", case .cat(Animal),
  - [ProtocolDecl](ProtocolDecl):
    (public) protocol CatP { var name: Str {get set} funcs inits } + extensions
  - [SwiftType](SwiftType)
  - [ClassDecl](ClassDecl):
    Any type decl, except protocol
    (public) struct Cat { var name: Str}
  - [EnumDecl](EnumDecl):
    Any type decl, except protocol
    (public) struct Cat { var name: Str}
  - [ExtDecl](ExtDecl):
    Any type decl, except protocol
    (public) struct Cat { var name: Str}
  - [StructDecl](StructDecl):
    Any type decl, except protocol
    (public) struct Cat { var name: Str}

# Protocols

  - [HasAccessModP](HasAccessModP)
  - [CanBeStaticP](CanBeStaticP)
  - [HasExtsP](HasExtsP)
  - [HasFuncsP](HasFuncsP)
  - [HasInitsP](HasInitsP)
  - [HasNameP](HasNameP)
  - [HasPropsP](HasPropsP)
  - [ExtDeclP](ExtDeclP)
  - [AnyTypeDeclP](AnyTypeDeclP):
    Struct, class, enum, extenson or protocol
  - [TypeDeclP](TypeDeclP):
    Struct, class, enum or extension
  - [SwiftP](SwiftP):
    any Swift identifier
  - [EnumCMDP](EnumCMDP):
    base for all commands processing enums
  - [TypeCMDP](TypeCMDP):
    base for all commands processing class, struct or enum declarations
  - [XCRangeP](XCRangeP)
  - [XCBufferP](XCBufferP)
  - [XCCMDP](XCCMDP):
    Xcode command (for extension)
  - [XCInvocationP](XCInvocationP)

# Global Typealiases

  - [SwiftT](SwiftT)
  - [IdxComment](IdxComment)

# Global Functions

  - [allTests()](allTests\(\))
