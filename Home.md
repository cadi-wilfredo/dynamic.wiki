import { Directive, ViewContainerRef } from '@angular/core';
import { ComponentFactoryResolver } from '@angular/core/src/render3';

@Directive({
  selector: '[mControlProvider]'
})
export class ControlProviderDirective {

  componentRef: any;

  constructor(
    private resolver: ComponentFactoryResolver,
    private container: ViewContainerRef
  ) { }

  ngOnInit() {
    // if (this.field && this.field.type) {
    //   const factory = this.resolver.resolveComponentFactory(
    //     this.field.type.serviceUrl ?
    //       fieldComponent[this.field.name] :
    //       defaultTypeComponent[this.field.type.type]
    //   );
    //   this.componentRef = this.container.createComponent(factory);
    //   this.componentRef.instance.field = this.field;
    //   this.componentRef.instance.group = this.group;
    //   this.componentRef.instance.class = this.class;
    // }
  }
}



this.form = this.formBuilder.group({
			data: this.formBuilder.group({
				pais: [""],
				tipo: [""],
				tipodoc: [""],
				tipocomunicacion: []
			}),
			direcciones: this.formBuilder.array([])
		});

		this.conf = {
			title: "Bene",
			form: [
				{
					path: ["data"],
					cols: 3,
					childs: [
						{ path: ["pais"] },
						{ path: ["tipo"] },
						{ path: ["tipodoc"] }
					]
				}
			]
		};





import { Component, OnInit, Input } from "@angular/core";
import {
	FormGroup,
	FormBuilder,
	AbstractControl,
	FormArray
} from "@angular/forms";

@Component({
	selector: "form-base",
	templateUrl: "./form-base.component.html",
	styleUrls: ["./form-base.component.scss"]
})
export class FormBaseComponent implements OnInit {
	@Input() form: FormGroup;
	@Input() conf: any;

	constructor(private fb: FormBuilder) {}

	ngOnInit() {
		console.log([this.form, this.conf]);
	}

	getType(ac: AbstractControl) {
		console.log(ac);
		return ac instanceof FormGroup
			? "group"
			: ac instanceof FormArray
			? "array"
			: "control";
	}
}


<form [formGroup]="form">
  <ng-container *ngFor="let item of conf.form">
    {{item.path | json}}
    {{ getType(form.get(item.path)) | json}}

    <ng-container *ngIf="getType(form.get(item.path)) === 'array'">
      x
    </ng-container>
    <ng-container *ngIf="getType(form.get(item.path)) === 'group'">
      xx
    </ng-container>
    <ng-container *ngIf="getType(form.get(item.path)) === 'control'">
      xxx
    </ng-container>
  </ng-container>
</form>




