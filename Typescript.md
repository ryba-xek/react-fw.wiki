# Typescript
Typescript is two things:

1. A JS-like language
2. A compiler

Typescript is made by Microsoft.

## Overview

### Syntax
TS tries to extend JS with syntax proposed in EcmaScript 6 & 7 standards and types.

This brings more Java into JavaScript:

Interfaces (as in C++ or Java)
![Interfaces](images/4.png)

Generics (as in C++ or Java)
![Generics](images/3.png)

Decorators (as in Python)
![Decorators](images/5.png)


#### Main benefit
Our main goal is that we now have contracts(typed data structures) between server API and our app and between different parts of app.

![Contract](images/2.png)

### Compiler
![compiler example](images/1.png)

TS does not generate any runtime type-checking code! It outputs almost the same code you wrote except for the types stripped.


## Practical use

Please first learn TS handbook: http://www.typescriptlang.org/Handbook

What you will encounter in the code:

### Imports
    
    import Action from '../../../core/Action'  --- this imports whatever exported with ‘export default’ statement and names it ‘Action’.
    import './template'  --- rarely used, this file will be included and run, but you get no links to its scope 
    import {Injector, IInjectable} from '../core/Injector'  --- this imports things named ‘Injector’, ‘IInjectable’ exported with ‘export’ statement (not export default!)
    import * as _ from "lodash";   --- do not use this. It is a compatibility fix for external JS libraries.
    import $ = require("zepto");   --- do not use this. It is a compatibility fix for external JS libraries.

### Generics

    class Action<T> {
        protected payload: T;
        
        constructor(payload: T = void 0) {
            this.payload = payload;
        }
        
        getPayload(): T {
            return this.payload;
        }
    }

    export class AddAdminSubmitted extends Action<AdminData> {
        protected name = 'AddEditAdminPanel:AddAdminSubmitted';
    }

This allows us to create a class which can be customized during inheritance by providing type declarations for it's innings.

### Decorators

    @class_injector
    class IndexPageController extends Controller implements IPageController, IInjectable { ... }

Class decorator just means it's a function which wraps constructor. Look at ‘class_injector’ source to understand more.

### Half-parametrized objects

    export type Injections = {[k: string]: string};
    
This just means that Injections object is an object with any number of string properties, and their value will be also a string.

### Types vs. Interfaces

    export type ServiceDefs = {[k: string]: IService};

    export interface IInjectable {
        injects:Injections  //{'app_property': 'application', 'store_property': 'store'}
    }
    
    Types appeared recently, practically they are very close to interfaces.
    *Use types for JSON and other data and interfaces for classes*.
    
### Strange bind() code everywhere

    constructor(props) {
        super(props);

        this.handleAddClick = this.handleAddClick.bind(this);
        this.handleCancelClick = this.handleCancelClick.bind(this);
        this.handleCloseAlertClick = this.handleCloseAlertClick.bind(this);
    }
    
By default class methods in JS don't bind to *this*. Typescript doesn't change this in any way.
So, we do it manually.