#How to Add a new Detector Processor
This page will describe the process for adding a new Processor to the analysis. In principle, you can add a Processor to handle specific detector types, or to handle those that already exist.

To add a new detector first a class must be constructed which defines its behavior by creating a .hpp and .cpp file. For example, the following section defines a new detector class called "Template". We will break down the header and source separately. 

##Header
####Doxygen Documentation
We use doxygen to document the software. This four line comment gives the name of the file, a brief description, the author and the date that it was originally written. 
    /** \file TemplateProcessor.hpp
     * \brief A Template class to be used to build others.
     * \author S. V. Paulauskas
     * \date October 26, 2014
     */
####Include Guards
The include guards should have the form displayed here. It's the name of the file/class with two underscores framing it. 
    #ifndef __TEMPLATEPROCESSOR_HPP__
    #define __TEMPLATEPROCESSOR_HPP__
####Local Includes
Since the template processor is derived from EventProcessor we will need to include the parent class header.
    #include "EventProcessor.hpp"
####More Doxygen comments
This provides a little bit more targeted description of the class. 
    //! A generic processor to be used as a template for others
#### Start of the class definition
This is the beginning of the class definition. The colon (:) tells us that this processor is derived from the EventProcessor.
    class TemplateProcessor : public EventProcessor {
####Public methods
Public methods should **always** be listed first since they are what people will need to know about when using the class.
    public:
####Default Constructor
The default constructor is called when instancing the class.
        /** Default Constructor */
        TemplateProcessor();
####Default Destructor
        /** Default Destructor */
        ~TemplateProcessor(){};
####Declare Plots
        /** Declares the plots for the processor */
        virtual void DeclarePlots(void);
        /** Performs the preprocessing, which cannot depend on other processors
        * \param [in] event : the event to process
        * \return true if preprocessing was successful */
        virtual bool PreProcess(RawEvent &event);
        /** Performs the main processsing, which may depend on other processors
        * \param [in] event : the event to process
        * \return true if processing was successful */
        virtual bool Process(RawEvent &event);
        /** \return The processed Template events */
        const std::vector<ChanEvent*> * GetTemplateEvents(void) const {
            return(&evts_);
        }
    private:
        std::vector<ChanEvent*> evts_;
    };
    #endif // __TEMPLATEPROCESSOR_HPP__